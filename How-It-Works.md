[Dansk](How-It-Works-da)

# How It Works

## The roles

- **Planner** – knows the whole goal but writes no code. Every call starts from the files
  (goal, `HANDOVER.md`, `analyse.md`, git log, earlier runs), so it never runs out of context.
- **Worker** – a coding agent (dsh, Hermes or Claude Code) that gets one small task with an empty context.
  With dsh, Claude Code can take over as an escalation worker after repeated failures; Claude Code can also be chosen as the worker for every task.
- **The orchestrator script** – runs the tests, decides pass/fail, commits, guards against
  cheating, retries and asks you.
- **You** – approve milestones and decide when something looks suspicious.

## The loop

```mermaid
flowchart TD
    G[Goal file] --> P[Planner]
    P -->|one milestone, 2-8 tasks| A{You approve<br/>or correct}
    A -->|corrections| P
    A -->|yes| W[Worker, fresh context]
    W --> T[Orchestrator runs the test]
    T -->|fails| R[Retry with the failure,<br/>escalate or ask the planner]
    R --> W
    T -->|passes| V[Test review + cheat guard]
    V -->|ok| C[git commit]
    V -->|suspicious| J{Judge}
    J -->|clear| C
    J -->|send back| W
    J -->|in doubt| A2{You decide}
    A2 --> C
    C -->|next task| W
    C -->|milestone done| M[Milestone review,<br/>analyse.md + HANDOVER.md]
    M --> P
```

1. **Planning.** The planner proposes **one milestone at a time** with 2–8 small tasks. Each
   task has a prompt, the files it may touch, a test command, a "done when" and a kind
   (`product` or `repair`). Up to
   `ORCH_CLOUD_MAX` (4) of the hardest tasks are marked ☁ for the cloud worker. From
   `HANDOVER.md` and `analyse.md` it reads the newest milestones, status and next steps, not
   just the start of the files. Feature wishes
   you sent with the **💡 Ønske** button or the `ønske` command are included: the planner plans
   tasks for each, or says there was no room in this milestone, so it waits and comes along with
   the next one (at most three times in a row), or that it cannot be done, so it is put off
   with a reason and a push. Planned wishes are written into the goal.
   Your standing instructions are included at every planning: **🧭 Stående instrukser**
   under ⚙ › Kørsel on the [web page](Web-View), saved in `<project>/.orch/USER_NOTE.txt`,
   and `"user_note"` in `plan.json` (both count; a copy of the same text is used once).
   After two milestones in a row that mostly repaired earlier work, the planner is told to
   move the overall goal forward in the next one.
2. **Approval.** You answer yes, stop or write corrections; the planner re-plans with them.
3. **Execution.** Each task runs in a new worker session. With the dsh worker, the worker can send a helper subagent with its own empty context to look something up in many files; when it would otherwise have to read more than about 8 files the task does not name, or a very long file or log where it does not know where the answer is, it must send a helper first and then read only the places the helper points to. If it reads 8 different files the task does not name itself without a helper, the orchestrator reminds it once while it works; the reminder lasts a few steps, goes away if it does use a helper, and is not used in the model test. Files the task itself names do not count. It is also told not to read a file over about 400 lines from one end, but to search first with grep and then read only the lines it needs. A helper can only read and search: it has read, grep and glob, but no shell and nothing that writes. The live proxy removes the other tools from its requests, and a call to one of them is replaced with a blocked message and logged. Its model calls show in Log and Live with 🧩, and at most one runs at a time locally (up to three in the cloud). The worker's own subagents can be turned on and off under ⚙ and with a switch on the Crew tab (only with the dsh worker); turned off, the worker gets no subagent tools and the rule about them is not in its prompt. The scout has its own switch. With `ORCH_SCOUT` on by default (off with `ORCH_SCOUT=0`) the orchestrator sends out a helper of its own before a big task (the task's files hold at least 50 KB of text) before the worker starts: it finds the places to change, and its short overview goes into the worker's prompt. It can only read and search, has 8 model calls and a time limit, and if it fails the worker starts without it. In the cloud it must answer after 3 minutes and has 6 minutes in all; with a local model it must answer after 2½ minutes and has 10 minutes in all. The scout can be turned on and off under ⚙ and with a switch on the Crew tab (only with the dsh worker). The overview is kept for later attempts at the same task.
4. **Test.** The orchestrator runs the task's test itself. The worker's own claims don't count.
5. **Review and guard.** New or changed tests are reviewed as soon as they pass, by DeepSeek,
   Claude, NVIDIA, Gemini or a local model; the [cheat guard](Safety-and-the-Cheat-Guard) checks the diff. If it
   flags something, a judge settles clear cases itself: the model chosen for the guard, else
   the planner (or Claude when the planner is local), and asks you about the rest. Then `git commit`.
6. **Milestone end.** The whole milestone diff is reviewed (see below). The planner writes the
   milestone's section in `analyse.md` and only what changed in `HANDOVER.md`, findings
   included, the milestone's whole gate runs again. The worker models then get a short review
   and a 1–10 score, shown in the Plan tab (see [Web View](Web-View#plan)), and it asks before
   the next milestone.

### The milestone review and commits made outside the orchestrator

The orchestrator only commits its own task commits (`<task id>: …`) and the closing
documentation commit. Commits the worker makes itself, although it is told not to, are
recognised from its log and count as the milestone's work. Every other commit made while the
milestone ran – by you, by another session, or "Manuelle ændringer før orchestrator-opgave" –
is not the milestone's work:

- files that only those commits changed are left out of the review diff;
- files they share with the milestone are marked in the diff, so only the milestone's part
  is reviewed;
- the reviewer gets the list of those commits under "BRUGERENS EGNE COMMITS" and is told they
  are out of scope: no findings about them, and no advice to revert or change them.

The reviewer must say when a problem happens; without a concrete scenario a finding is only minor. After the diff it also gets the changed files in full, as far as there is room.

Your standing instructions are given to the reviewer too, and no finding may contradict them.
The documentation step also gets the list, so `HANDOVER.md` does not credit your commits to
the milestone.

### The closing documentation step

- **One section per milestone.** The section (`## M34 – …`) replaces any section `analyse.md`
  already has for the same milestone – often written by the milestone's own documentation
  task – instead of being appended. Older copies are removed, so running the step again gives
  no duplicate. The planner sees the existing section and is asked to keep its facts and the
  wording of its key terms.
- **Only what changed is written.** The planner does not write the whole `HANDOVER.md`: it
  writes the milestone's section (replacing the one already there), general sections that are
  no longer true (a section it has read in full, not another milestone's) and the next steps
  under `## Næste 3 skridt`, which end up last in the file. Other milestones' sections, the
  introduction and sections you wrote stay word for word. It is told never to reword text to
  get around a test's forbidden words.
- **The whole gate runs again.** The milestone's gate passed before this step, so the tests
  of all its done tasks run once more – those that wrote `analyse.md` or `HANDOVER.md` first,
  the last task's test (usually the combined gate with older milestones' regression gates)
  last – stopping at the first red one. A red test gets one more try before the new text is
  blamed; if it passes the second time, the new text stays and the log says the test is
  unstable and the documentation is not the cause. If the new text breaks the gate, the old
  text is put back as sparingly as possible: first only `analyse.md`, then only `HANDOVER.md`, then both.
  What was undone is written in the commit message (`Doc-gate: …`), in the log and sent as a
  push. If the gate is red even without the new text, the new text is kept and that is
  reported. `ORCH_DOC_GATE=0` turns the re-run off.

## When a task fails

| Situation | What happens |
|---|---|
| Test fails | The worker gets a new attempt with the test output. Before that, the failure reviewer looks at the failure and sends its guess at the cause along ([fail reviews](Cloud-Worker-and-Reviews#reviews-of-failed-tests)). DeepSeek does it by default. |
| Local model failed twice | The cloud worker takes over (up to 2 attempts) and builds on the uncommitted changes. See [Cloud Worker](Cloud-Worker-and-Reviews). |
| Still failing | The planner decides: retry, split the task, skip it, or ask you. When it asks you, it first explains in plain words why the worker is stuck and recommends one way forward; you see this in the question and in the push message. Uncommitted changes from a task that is given up are saved with `git stash`. A task that is split into smaller tasks is shown as **↳ delt op** (split) in the web view instead of failed. When a task is split, new notes (`.txt`, `.md`, `.csv`, `.log`) the worker left in `findings/` that are not the task's own files are committed and kept for the smaller tasks. |
| Test review finds important problems | The test is reviewed as soon as it passes and the worker gets the findings at once (the test bridge exits with code 4); the task is sent back at most twice: first with all important findings, then once more with only those still not solved; new findings wait for the milestone review. |
| Test already passes without the task's changes (`ORCH_RED_TEST=1`) | The test doesn't show that the task works; the task goes back to the worker once with the output. |
| Local model still failing, Claude Code installed | With the dsh worker, after `ORCH_CLAUDE_ESCALATE_AFTER` failed attempts (default 3) the next attempt runs on Claude Code (`claude -p`, your subscription) instead. `0` turns it off; the setting is under ⚙ (0, 2–5). |

Before a new attempt starts it gets a handover from the previous attempt, made from its log without a model call: the files it changed and read (most used first), its last commands, its last words and what is uncommitted now. It is told to start with those files and not repeat a solution that already failed. An attempt that was cut off does not count, and a log from before the task was started over is not used.

### Claude Code as escalation worker

When the dsh worker has failed a task `ORCH_CLAUDE_ESCALATE_AFTER` times (default 3) and
`claude` is on PATH, the next attempt runs on Claude Code instead of dsh. It uses the model
from the Claude planner setting (`ORCH_CLAUDE_MODEL`; empty = Claude Code's own default) and
your subscription, so no API cost is counted. It runs without the sandbox and runs the task's
test itself, and it may not commit or touch git history; web fetch and web search are
disallowed. Tool calls are shown in the log as with dsh, and the log line is marked 🟠 Claude
Code. The orchestrator still runs the test and commits afterwards.

The session is saved: when it starts, the log shows the session id (`🟠 Claude-session: <id> …`, also written to the live file), so you can open the session afterwards in the project folder with `claude --resume <id>`.

Claude Code runs without `ANTHROPIC_API_KEY` in its environment, so it always bills your Claude subscription and not the API account – also when the key is set for the planner's API fallback.

### Claude Code as the worker for every task

Choose **🟠 Claude · Opus** or **🟠 Claude · Haiku** in the worker pill at the top or set
`--worker claude` (settings: `worker = claude`, `ORCH_CLAUDE_WORKER_MODEL`; `opus` is the
default, and Opus gets bigger tasks than Haiku). Then Claude Code does every task, and the
planner is told so: no local model and no cloud worker is used. DeepSeek is only used for
reviews, if `DEEPSEEK_API_KEY` is set and reviews are on. The run bills your Claude
subscription, so no API cost is counted in the statistics.

It runs without the sandbox and runs the task's test itself, and it can look at images. It
still starts every task with an empty context, does no web lookups, and may not commit or
touch git history. The log line is marked 🟠 with the model name, e.g. `🟠 claude-opus`.

- **The subscription limit is reached:** the run waits until the limit opens again (the
  reset time Claude Code reports, or half an hour if none is given) and then runs the
  attempt again. A pause stops the run, and choosing another worker on the web page continues
  at once. The attempt doesn't count as failed.
- **Claude isn't signed in:** the run asks you to sign in with `claude auth login` in a
  terminal, and then retry. The attempt doesn't count as failed.

If the run has already changed files when the limit is hit, the next attempt is told to
continue from the uncommitted changes.

## Special cases

- **Flaky tests.** If a test failed earlier in the same task and then passes, it is run once
  more. If the repeat fails, it counts as failed with "USTABIL TEST" (unstable test), so
  worker and planner know it is timing-dependent. `ORCH_TEST_RECHECK=always` re-runs after
  every pass, `never` turns it off.
- **No changes.** If the test passes but the worker changed no files (besides `.orch`), the
  task is not committed by itself. You choose: try again, accept as done, stop, or write a
  message to the worker, which then tries again with your message.
- **Infrastructure errors.** If the worker fails with something like "SERVER: 502", "Ollama
  not available", "Strata not available" or no answer at all, and changed nothing, the attempt
  doesn't count and the test isn't run. If Ollama is down, the orchestrator waits (one push),
  then retries – at most 3 times per task. If the worker runs on Strata and Strata doesn't
  answer, the orchestrator starts Strata again and waits the same way.
- **The model goes in circles.** The live proxy warns "⚠ modellen gentager sig" (the model is
  repeating itself) when the last 400 characters of a model call already appeared twice in
  the same call; the orchestrator also warns when the worker calls the same tool with the
  exact same arguments 3 times in a row, or goes back and forth between the same two calls
  for 3 rounds. Each gives one push per attempt. When the worker
  repeats itself, the guard sends a fixed tip into the running attempt at once ("Du går i
  ring" – you are going in circles), and the failure reviewer looks at the latest steps and the changes
  so far (DeepSeek by default) and replaces it with a concrete tip; at most `ORCH_LOOP_REVIEWS` (2) reviews per
  attempt. The tip and the review are told what the orchestrator itself saw in the newest
  run of the test outside the sandbox – passed, failed, still running or not run – and
  whether the files have changed since, so they never call a test passed when it failed. A tip only reaches the model with a new request, so when an answer goes round in
  circles the live proxy cuts it off and asks again with the tip, inside the same answer to
  the worker – at most twice per model call, and not while a tool call is under way. Repeated
  waiting on a background job (`job_output`, `wait_agent`) gets no tip and stops the worker
  only after five times the limit (40 calls in a row by default) and only when the same wait
  has lasted at least 30 minutes, in case the job never ends; a call that waits on a job is
  no part of a round, and the model test gets no help. The tip goes into the worker's next model calls and
  disappears when the worker moves on. After `ORCH_LOOP_ABORT` identical tool calls in a row
  – or that many rounds of two calls taking turns – (default 8; `0` turns it off) the worker
  is stopped, the attempt counts as failed, and the
  next attempt gets a note about what the worker went round in circles on. A review on its
  way gets to answer first, and the tip gets 3 calls to work; twice the limit always stops.
  If the attempt is stopped anyway, the review follows to the next attempt.
- **The time limit is reached.** A dsh worker that is writing its answer or a file when the time is up gets a third more, at least 10 minutes, once per attempt. When the attempt is stopped anyway, the next attempt is told to continue from what is already written in the project, and the planner gets the figures: minutes, model calls, time spent waiting for the model's first word, the largest context use and any extra time. It is told not to blame the context or the task size when the figures do not show it.
- **Interrupted attempts.** If the orchestrator stops mid-attempt (Ctrl+C, closed window,
  killed process), that attempt doesn't count when you start again.
- **A stale `RUN.json`.** `.orch/RUN.json` names the running orchestrator's pid and start
  time; the supervisor removes it when the run ends. Windows reuses pids, so a file left
  behind (e.g. after a killed supervisor) can point at an unrelated process. The web page
  only counts the run as alive – and **⛔ Nødstop** only kills it – when that process was
  created before the time in `RUN.json`, i.e. when it really is the orchestrator.
- **Prose in the test command.** The test command is code, but the planner sometimes
  writes an explanation into it (e.g. `python tests\test_x.py -> exit 0; findings/x.txt
  slutter med OK`). Before the test runs, the orchestrator keeps only the real commands,
  saves the cleaned command on the task, and logs a warning with what was skipped. Otherwise
  PowerShell would run every piece, and a bare file name opens that file in its program (a
  `.txt` file in Notepad) so the test always fails.
- **Snapshots.** Before each worker attempt the working tree is saved as a commit under
  `refs/orch/<task>/<attempt>` (without touching HEAD), so a failed attempt can be inspected
  or restored. Off with `ORCH_SNAPSHOT=0`.

## New code without a restart

`run` starts the orchestrator itself as a child process. Between tasks (and before planning
a new milestone) it checks whether `orchestrator.py`, `liveproxy.py`, `strata_server.py`, `worker_score.py`, `worker_lessons.py`,
`orch_common.py`, `scout.py`, `image_looks.py`, `report_review.py` or the orchestrator's `tests/check_report.py` changed. If so, and
the new code compiles, it saves its state and restarts on the new code ("↻ Ny
orchestrator-kode fundet"). The running task is always finished first; new code with a
syntax error is ignored (with one warning). The same mechanism applies settings saved on the
[web page](Web-View#settings).

`webview.py` reloads itself inside the running server, and open pages reload themselves when
the page changes.
