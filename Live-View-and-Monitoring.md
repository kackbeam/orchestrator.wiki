[Dansk](Live-View-and-Monitoring-da)

# Live View and Monitoring

A model step can take 20 minutes or more before anything is "finished". The orchestrator
gives you several ways to see what's happening in the meantime.

## In the browser

The **Live** tab of the [web view](Web-View#live) shows the model's thinking, its tool calls
and a to-do list while it writes. That's the easiest way.

## In the main terminal

With the dsh worker (default) the terminal shows what the worker does after each step:

```
[22:22:52]     ▸ write: tools\dc6.py
[22:26:50]     ▸ pwsh: python tools\dc6.py --check  [kontekst 21k/256k = 8%]
[22:27:08]     » RESULTAT: Round-trip OK for 40 filer ...
[22:27:08]     worker brugte 3 trin, største kontekst 21k af 256k (8%)
```

- `▸` a tool call (write a file, run a command …), `»` text from the worker, `✘` an error.
- `[kontekst …]` is the context the worker had at its last finished step. The window size
  comes from Ollama (the loaded model); `ORCH_CONTEXT_MAX` overrides it.
- All events are saved in `.orch\logs\<task>-<attempt>.events.jsonl`.
- With `--worker hermes` there is no live view; model calls and tokens are shown when the task ends.

A heartbeat line every minute tells you what the model is doing:

```
worker arbejder ... 12 min · tænker · 3.412 tokens (19 tok/s) · "…last text"
worker arbejder ... 14 min · modellen læser prompten (2 min, intet output endnu)
⚠ modelkald #7 blev afbrudt af dsh efter 10.0 min (11800 tokens) – timeout?
```

(*working … · thinking · tokens* / *the model is reading the prompt, no output yet* /
*model call #7 was cut off by dsh – timeout?*). If nothing has come for more than 90 seconds,
it says "stille i N min" (quiet for N min) and why.

Planner calls have a heartbeat too: every minute the log says how long the call has run, what
it does and how many tokens it has written, e.g. `planlægning ... 12 min · skriver · 3.412
tokens`. Claude does not show its thoughts, so while a Claude planner has written nothing yet
the line says `tænker` (thinking) instead of `venter` (waiting), and adds how long the newest
three finished calls of the same kind took in all, e.g. `plejer at tage 16–28 min i alt`
(usually takes 16–28 min in total); calls that wrote no tokens do not count.

While the worker waits for a test it ordered through the [test bridge](Sandbox-Test-Bridge-and-Image-Tool), the heartbeat says so every minute instead of what the model does, e.g. `worker arbejder ... 14 min · venter på testresultat · 2 min af op til 30 min` (waiting for the test result, 2 min of up to 30 min), and `venter på review af testen · 2 min` (waiting for the review of the test) while the test is reviewed. In the Log tab of the [web view](Web-View) such a line reads `venter på testresultat · 2 min af op til 30 min`.

## Watching the model write: `live`

```powershell
python orchestrator.py live <project>
```

Run it in a second PowerShell window. It follows the newest live file and switches to the
next task by itself; it also shows the planner's calls (planning, reviews, documentation,
judging failed tasks) while the planner writes them (DeepSeek, NVIDIA, Claude and local
models). Ctrl+C only stops the view.

### How it works: the live proxy

For local models the orchestrator starts a small proxy between dsh and the local model
server (`liveproxy.py`) – Ollama, or Strata when the worker runs on Strata. It passes
everything through unchanged and at the same time writes the
model's text – thinking, answer and tool calls – to `.orch\logs\<task>-<attempt>.live.txt`.
Planner calls go to `.orch\logs\planner-*.live.txt`. When a model call's answer goes round in
circles, the proxy can cut it off and ask again with the guard's tip, inside the same answer
to the worker (at most twice per model call).

dsh's subagents talk to the model through the same proxy. Their model calls are written to the same live file as cards marked 🧩 subagent <name>: <task>, and the log gets lines when one starts, calls a tool, gets its answer or is cut off (`🧩 subagent <name> …`). Overlapping calls are written one after the other, so they are not mixed, and each call has its own token and time figures.

- The proxy is attached with `--patch .orch\logs\dsh-live.patch.yml`: a copy of your headless
  profile's Ollama section with only the address changed (for Strata, its model is added to
  the copy's Ollama model list). Your own dsh config isn't touched. The same overlay turns off
  five dsh parts the worker does not use – the workflow tool, the subagent fork tool, the
  browser tool, the goal tool and the skill tool – so their descriptions do not go into every
  model call (about 3,200 tokens). With the worker's own subagents turned off, the overlay
  also turns off the subagent tools (`tool-subagent` and `tool-subagent-control`).
- The same overlay raises two dsh limits for Ollama to 60 minutes
  (`ORCH_DSH_MODEL_TIMEOUT_MIN`): the whole call (normally 10 min) and stream idle time
  (normally 5 min). Ollama sends a tool call in one piece when it's done, so writing a big file
  means more than 5 minutes of silence – without the overlay dsh gave up and restarted the
  step again and again.
- The proxy sends a small keep-alive every 30 seconds. If dsh hangs up, the proxy closes the
  call to Ollama so the model doesn't keep computing an answer nobody waits for.
- For a cloud call the proxy also watches for silence: if the call has given nothing new for
  `ORCH_STALL_S` (300 s), it stops it and asks again inside the same answer when no half tool call
  or half event has gone to the worker; otherwise the worker gets an error and tries again
  itself. If the answer is already complete, it just ends. Keep-alive comments from the server
  do not count as new. Twice in a row, the task moves to another model. A local model is never
  watched this way.
- An answer's text streams as usual, but its tool calls are only passed on when the whole
  answer is in, so a shell command can be checked first. A command that would stop programs by
  name (`Stop-Process -Name`, `taskkill /IM`, `pkill`, `killall` …) is replaced with a message
  that it was blocked – the worker's harness never sees it – and the log says 🛡 blokeret.
  A subagent can only read and search: the proxy removes its other tools from its requests,
  and a call to one is replaced with a blocked message the same way; the worker itself may
  use all its tools. A subagent the orchestrator sends out before a big task has a limit on
  model calls and time: in its last call, and once its time to answer has come, the tools are
  turned off and it is told to write its final answer. The scout before a big task must answer
  after 3 minutes in the cloud (6 minutes in all) or after 2½ minutes with a local model
  (10 minutes in all).
- For OpenCode Go the proxy adds the headers the provider wants on every call (a program name
  and a session id), and it is then used even with `ORCH_NO_LIVE=1`, because dsh does not send
  them; each worker attempt and each subagent gets its own session id.
- `ORCH_NO_LIVE=1` turns the proxy off (and the old dsh limits apply again), except for
  OpenCode Go. With a Strata worker the overlay is still written, without the proxy, because
  the profile only knows Ollama.
- The proxy estimates tokens from the text length (about 4 characters per token, at least
  1 per streamed piece), because cloud APIs such as NVIDIA and DeepSeek often send several
  tokens per piece and tool-call arguments in big bursts. When the stream carries the
  model's own count (`usage.completion_tokens`), that count is used instead.
- When a model call ends, the proxy's last line sums up tokens, minutes and the generation
  speed (`tok/s`), e.g. `===== slut: 11800 tokens på 10.0 min (42 tok/s) =====`.
- `tok/s` is only shown once the model has generated for at least 3 seconds. In a short call
  much of the output arrives in one burst at the end, so the time from the first to the last
  piece is far too short to measure the speed; the number is left out instead (in the end line
  and in the heartbeat line).

## Context usage

```powershell
node kontekst.mjs C:\path\to\project --watch
```

Shows model, tokens used of the context window, steps and compactions for the newest dsh
session in the project, every 30 seconds (without `--watch`: once). The number updates after
each step, not while the model thinks.

## Logs

Everything is in `<project>\.orch\logs\` (not in git):

| File | Contents |
|---|---|
| `orchestrator.log` | Copy of the console (what the web Log tab reads) |
| `<task>-<attempt>.*` | Prompt, reply, reasoning, test output, events, live text, bridge runs |
| `<task>-<attempt>.context.json` | The attempt's worker, model and context size, and whether the model changed since the last attempt |
| `last-worker.json` | The last worker and model, so the next attempt can see whether the model changed |
| `scout-<task>-<base>.md` | The helper's overview before a big task, kept for later attempts at the same task |
| `planner-*.live.txt` | Planner calls as they were written |
| `planner-context.json` | How much of its context the planner used in its latest call, for the planner gauge on the phone (reviews do not count) |
| `vision\` | Copies of the pictures the vision model saw, with the question and the answer (the newest 200 per project), shown from the 👁 line in the log |
| `review-M<n>.md` | Milestone review |
| `cloud-usage.jsonl` | Every cloud call with tokens and estimated cost |
| `push-log.jsonl` | Every push and whether it was sent |
