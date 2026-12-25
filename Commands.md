[Dansk](Commands-da)

# Commands

All commands are run with `python orchestrator.py <command> …`.

```powershell
python orchestrator.py init   <project> --goal-file mål.md [--offset N]
python orchestrator.py run    <project> [--planner deepseek|nvidia|gemini|opencode|claude|local] [--worker dsh|hermes|claude] [--no-cloud | --cloud-only]
python orchestrator.py status <project>
python orchestrator.py pause  <project>
python orchestrator.py svar   <project> <text>
python orchestrator.py ønske <project> <text>
python orchestrator.py tip    <project> [--planner deepseek|nvidia|gemini|opencode|claude|local]
python orchestrator.py live   <project>
python orchestrator.py web    [<project>] [--port N] [--wait] [--stop] [--restart]
python orchestrator.py notify
python orchestrator.py doctor [<project>]

python bench.py planner --kind deepseek|claude|nvidia|gemini|opencode|local [--model M] [--cases quick|full]
python bench.py worker  --kind cloud|nvidia|gemini|opencode|local [--model M] [--cases quick|full]

python speed_test.py [--runs N] [--models a,b] [--local] [--local-model M]
```

## init

Creates `<project>\.orch\` with the goal.

| Option | Meaning |
|---|---|
| `--goal-file FILE` | The goal file (see [Writing a Goal File](Writing-a-Goal-File)). |
| `--offset N` | N milestones were already done without the orchestrator; numbering continues at M(N+1). |

## run

Plans, executes, tests and commits until you stop it or it asks you something. Also starts
the [web view](Web-View) on port 8765.

Only one `run` at a time per project: a lock file `.orch\RUN.lock` holds the supervisor's
pid, and a second `run` on the same project says it is already running. A stale lock from a
killed process is cleaned up automatically. Only one project runs at a time: a `run` in a
terminal is refused while another project runs, and tells you to pause that project first or
put the project in the queue on the web page.

| Option | Meaning |
|---|---|
| `--planner deepseek` | Default. DeepSeek (`DEEPSEEK_API_KEY`). The cloud worker's provider setting does not change the planner. |
| `--planner nvidia` | NVIDIA NIM (`NVIDIA_API_KEY`), with Nemotron 3.5 Super 120B by default (`ORCH_NVIDIA_PLANNER_MODEL` changes it). Reviews still use DeepSeek. |
| `--planner gemini` | Google Gemini (`GEMINI_API_KEY`), with Gemini 3.8 Flash by default (`ORCH_GEMINI_PLANNER_MODEL` changes it). It has a free quota with limits per minute and per day; at the minute limit the call waits as long as Google asks, and at the daily limit it fails. Reviews still use DeepSeek. |
| `--planner opencode` | OpenCode Go (`OPENCODE_GO_API_KEY`), with `deepseek-v4.1-flash` by default (`ORCH_OPENCODE_PLANNER_MODEL` changes it). It has a subscription with limits per 5 hours, week and month; when the limit is reached, DeepSeek plans instead. Reviews still use DeepSeek. |
| `--planner claude` | Claude via the Claude Code CLI (subscription), with `ANTHROPIC_API_KEY` as fallback. Model from `ORCH_CLAUDE_MODEL`: `opus`, `sonnet` or `haiku`; empty = Claude Code's own default. |
| `--planner local` | Local model in Ollama (`ORCH_LOCAL_MODEL`). |
| `--worker dsh` | Default. DeepSeek Harness, headless profile. |
| `--worker hermes` | Hermes Agent (`hermes -z`), with `qwen4-35b-64k:latest` and the Ollama provider from Hermes' `config.yaml` by default. |
| `--worker claude` | Claude Code (`claude -p`, subscription) for every task; model `opus` or `haiku` from `ORCH_CLAUDE_WORKER_MODEL` (default Opus). DeepSeek is then only used for reviews. |
| `--no-cloud` | Everything runs locally; no cloud worker and no cloud reviews. |
| `--cloud-only` | Every task runs on the cloud worker. |

Settings saved on the web page win over these flags.

## status

Shows the current milestone, its tasks and their status.

## pause

Stops after the task that is running now (it is finished and committed first). On the
web view the **⏸** button also offers *after this milestone* and *at a set time* (no new task
starts after that time), while **⛔ Nødstop** (tap twice, 1–5 seconds apart) stops the run at
once without finishing the current task. The same as
placing an empty file `PAUSE` or `PAUSE.txt` in `<project>\.orch\`. A PAUSE file that is
already there when `run` starts is removed as stale; one that cannot be deleted makes the run
warn that it will pause again and to delete it. A PAUSE file that cannot be deleted (e.g.
locked or read-only) still pauses, and the log says to delete it; if it is taken away on the
web page first, the pause is cancelled and the run continues. `run` continues with the next task.

## svar

Answers a pending question from another window ("svar" = answer), e.g.
`python orchestrator.py svar C:\proj j`. The web page uses the same mechanism.

## ønske

Wish for a new feature ("ønske" = wish; `onske` and `wish` work too), e.g.
`python orchestrator.py ønske C:\proj "Mulighed for at udskrive loggen som PDF"`. The wish is
saved in `.orch\WISHES.json` and the planner takes it into the next milestone, planning tasks
with code, test and documentation for it. At approval each wish is planned (and written into
the project's goal, so it keeps working). If there was no room in the milestone it stays
waiting and comes along with the next milestone by itself (at most three times in a row); if
it cannot be done it is deferred with a reason and a push. When the milestone is done, the
wish is marked done. You can also send and manage wishes on the
[web view](Web-View) with the **💡 Ønske** button. Without a text the command shows the list of
wishes with their status.

## tip

Asks the planner for one concrete tip about the project or about how the orchestrator runs,
based on the project's current state and the latest log. The answer is saved in
`.orch\PLANNER_TIP.json` (not in git) and shown in the **📝 Tip** sheet on the
[web view](Web-View). A tip from the command line is only shown. A tip asked for on the web
page is sent to the worker as soon as it is ready, unless it is not about the coding or the
worker started another task meanwhile; you can take it back until the worker has seen it, and
the sheet then offers **📨 Send planlæggerens tip til workeren** and **✏️ Rediger først**.
The tip comes with a short reason and a suggested message to the worker. With a local planner,
when the worker runs on Strata, Strata answers the tip too.

While a task runs, a tip asked for on the web page is a check of the worker instead: the
planner sees the task, the worker's latest steps, the changes so far and the test output, and
judges whether the worker is on track, going round in circles or off course. A worker on track
gets no message; otherwise the tip is sent at once as before.

| Option | Meaning |
|---|---|
| `--planner …` | Which planner answers: `deepseek`, `nvidia`, `gemini`, `opencode`, `claude` or `local`. Default is the planner saved in the project's settings, otherwise DeepSeek. |

The optional question is set in the environment variable `ORCH_TIP_QUESTION`; empty gives the
most important tip now. On the web view you write the question in the sheet.

## live

Shows the newest model output in the terminal while it is being written – the worker's
thinking, text and tool calls, and the planner's calls. See
[Live View and Monitoring](Live-View-and-Monitoring).

## web

Starts the web view by itself.

| Form | Meaning |
|---|---|
| `web <project>` | Web view for one project, e.g. when nothing is running, or to print the links again. |
| `web` | The shared page for all projects. It starts again by itself if it closes (see `autostart.ps1`). |
| `web --wait` | Start the shared page; if the port is busy (a `run` owns it), wait and take over when it ends. |
| `web --stop` | Stop the shared page. It stays stopped until you start it yourself; projects that run go on. |
| `web --restart` | Restart the shared page; projects that are running go on. |
| `--port N` | Another port than 8765. |

## notify

Sets up and tests [push notifications](Push-Notifications). The first run creates a random
topic in `notify.txt`; the next run sends a test message.

## doctor

Checks the setup without starting a run. It prints ✔ for each item that works and ⚠ for
each warning: Python version, git, PowerShell, dsh, Ollama, the cloud provider (name, base
URL and whether its key is set), Claude if available, the headless dsh profile, the web port,
the web token and registered projects.
With a project it also checks the project's plan, shows the next milestone and task, and
says whether a run is already active.

## bench.py (model test)

Gives a planner or worker model fixed test tasks, scores them and adds the result to the
leaderboard on the web view. See [Model Test](Model-Test).

| Option | Meaning |
|---|---|
| `planner` / `worker` | What to test. |
| `--kind` | Planner: `deepseek`, `claude`, `nvidia`, `gemini`, `opencode` or `local`. Worker: `cloud`, `nvidia`, `gemini`, `opencode` or `local`. `deepseek` and `cloud` always use DeepSeek, whatever the cloud-worker setting says; `nvidia` uses NVIDIA NIM; `gemini` uses Google Gemini; `opencode` uses OpenCode Go. |
| `--model M` | The Ollama model (for `local`), the NVIDIA model (for `nvidia`: `nvidia/nemotron-3-ultra-550b-a55b`, `nvidia/nemotron-3.5-super-vl-120b-a12b`, `qwen/qwen4-35b-a3b` or `thinkingmachines/inkling-2-mini`; optional for the planner, which defaults to Nemotron 3.5 Super 120B), the Gemini model (for `gemini`, required for both planner and worker: `gemini-3.8-flash`, `gemini-helium`, `gemini-4-hydrogen`, `gemini-3.6-flash`, `gemini-3.5-flash-lite` or `gemini-3.1-flash-lite`), the OpenCode Go model (for `opencode`, required for both planner and worker: `deepseek-v4.1-flash`, `glm-5.3`, `glm-5.3-flash`, `kimi-k3.1-pro`, `hy4-flash` or `mimo-v2.6-flash`), or a specific DeepSeek model; with `--kind claude` it picks `opus`, `sonnet` or `haiku` (empty = Claude Code's default); names may contain `/` and `@`. |
| `--cases quick` | Default: only the easy task. `full`: every case (three planner tasks, five worker tasks). |

For a test with `--kind local`, `--model` can also be a Strata model (`strata-qwen4-35b-128k` or `strata-glimmer-1.5-abliterated-128k`), as planner or worker, when Strata is installed.

## speed_test.py (speed test)

Measures how fast models write, separate from the [model test](Model-Test): the same prompt
(a long Danish text about how a kettle works) is streamed to each model, 3 times by default,
with no tools and no grading (at most 600 tokens per run). It covers DeepSeek
(`deepseek-flash`), the NVIDIA NIM models, the Gemini models and the OpenCode Go models, and with `--local` also a
local Ollama model (`qwen4-35b-128k:latest` by default). Gemini thinks without streaming it,
so its thinking gets room and is not counted in the speed. Every run is appended to `bench\speed_results.jsonl`,
and the average tokens/s per model is printed at the end. A model that gives no answer within
90 seconds counts as a failed run, and its remaining runs are skipped. If Strata has a model loaded, it lets go of the graphics card first. The same test can be
started under ⚙ in the [web view](Web-View#speed-test).

| Option | Meaning |
|---|---|
| `--runs N` | Runs per model (default 3). |
| `--models a,b` | Only these models, by model name. |
| `--local` | Also test a local model via Ollama. |
| `--local-model M` | Which Ollama model `--local` uses (default `qwen4-35b-128k:latest`). |

## reverse.py (reverse engineering)

Unpacks or decompiles a program and creates a new project for analysing it. See
[Reverse Engineering](Reverse-Engineering).

```powershell
python reverse.py create FILE [FILE ...] "QUESTION" [--name NAME] [--root FOLDER] [--planner KIND[:MODEL]]
                  [--worker KIND[:MODEL]] [--rules TEXT] [--local]
python reverse.py install TOOL
python reverse.py tools
```

| Command | Does |
|---|---|
| `create` | Unpacks or decompiles the program(s) into a new project. One or more files (up to 20) become one project with one question; they must be of the same kind. Amiga disks (.adf) and programs work too. `--name` sets the project name (default `re-<file name>`); `--root` sets the working folder as a full path (e.g. `C:\Analyser`), where the project gets its own subfolder, and empty puts it next to the orchestrator; `--planner` picks the planner that starts the analysis: `deepseek`, `claude` (with `:opus`, `:sonnet` or `:haiku`), `nvidia` (with `:model`), `gemini` (with `:model`), `opencode` (with `:model`) or `local` (with an optional `:model`); `--worker` picks the worker that does the tasks: `deepseek`, `claude` (with `:opus` or `:haiku`; default `opus`), `nvidia:model`, `gemini:model`, `opencode:model` or `local` (with an optional `:model`); `--rules` gives your own rules for the worker (at most 4000 characters), saved as `worker_extra_rules` in the new project; `--local` uses only the local model, so no code goes to the cloud, and wins over `--planner` and `--worker` (a local model chosen with `--planner local:model` or `--worker local:model` is kept); the cheat guard then asks you every time. |
| `install` | Fetches one of the tools: `7zip`, `ilspy`, `jadx`, `ghidra`, `jdk` or `rea`. |
| `tools` | Lists the tools with what they do, where they come from and whether they are present. |

The web view starts the same commands in the background.

## Helper scripts

| Command | What it does |
|---|---|
| `.\autostart.ps1` | Puts the shared web page in Windows' Startup folder, and makes a task in Windows' Task Scheduler that starts it again within a minute if it closes. |
| `.\autostart.ps1 -Remove` | Removes both again. |
| `node kontekst.mjs <project> [--watch]` | Model, context used, steps and compactions of the newest dsh session. |
| `python speed_test.py` | Speed test: the same prompt, 3 runs per model, no tools; average in tokens/s. |
| `python docs_sync.py --install` | Puts post-commit and post-merge hooks in `.git/hooks` that update README and the wiki after each commit, merge and pull in the main folder with DeepSeek; an existing hook that is not docs_sync is left alone. In a git worktree it does nothing. `--uninstall` removes the hooks again, `--dry-run` shows the edits without writing or fetching the wiki. |
| `python check.py` | Checks Python syntax, the page's JavaScript and all tests, in parallel. `--install` runs it before every commit as a git hook; `--uninstall` removes the hook again. |

Skip one commit with `ORCH_DOCS_SYNC=0`, or turn it off for good with an empty file `.docs-sync-off` in the orchestrator folder.
