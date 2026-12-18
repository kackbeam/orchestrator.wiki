# Web View

`run` starts a small web server (port 8765) so you can follow and steer the orchestrator from
your phone. There is also a shared page that runs all the time and shows every project.
The interface is in Danish; this page explains it in English. It's built phone-first but
works on a big screen too.

| Plan | Live | Settings |
|---|---|---|
| ![Plan](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-plan.png) | ![Live](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-live.png) | ![Settings](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-settings.png) |

## First visit and access

- At start, `run` prints links with a secret key (`?k=…`). Open one **once** on the phone;
  the browser then remembers the key in a cookie, and the address without the key works.
- Choose "Add to Home screen" in the browser menu to get an app icon.
- The key lives in `web-token.txt` in the orchestrator folder. Delete the file to make a new
  one (the phone then needs the new link).
- Without the key you only get "Ingen adgang" (no access). Changes (answers, pause, settings)
  also need the cookie and a special request header.
- Away from home: use [Tailscale](Remote-Access-with-Tailscale). Never open the port in your router.

## The top card

Always visible: what the worker is doing right now (reading the prompt, thinking, writing,
calling a tool, running a tool), the model-call number and a ticking clock, context used, a
short status line, and a segmented progress bar for the milestone. The footer shows planner
→ worker, time on the task, attempt, context %, tokens/s, the task's cloud cost and the run's
total, plus **⏸ Pause**.

## Tabs

### Log
Everything the console prints, as readable rows: time, an icon per kind of line, text. Each
task is a foldable section with chips (running / passed / failed / sent back / stopped,
attempt, tool calls, duration, model). Finished sections fold themselves.

- Filters **Alle / Vigtige / Fejl** (all / important / errors); the ⚠️/❌ counter jumps to errors.
- 🔍 search hides non-matching rows.
- Paths are shown relative to the project, file names in bold.

![Log on a computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-log.png)

### Live
The model while it works, split in three:

- **💭 Overvejelser** (thoughts) – the model's thinking, grouped per model call; code in
  thinking is shown as code blocks.
- **🛠 Handlinger** (actions) – each model call is a card with its tool calls: files read,
  edits shown as a small diff, files written, commands run (with the description and the full
  command when opened).
- **📋 To-do** (right side) – the worker's own to-do list if it made one, otherwise the plan
  and steps extracted from its thinking.

Both dividers can be dragged (the vertical one has a large invisible grab zone around its
knob); tap the vertical one to hide or show the to-do pane. "↓ nyeste" (newest) resumes
following.

![Live view on a computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-live.png)

### Plan
- A road map of milestones (M1…Mn) and the project's goal.
- The current milestone: progress ring, time used, estimated time left and finish time,
  attempts, DeepSeek cost, a bar where each segment's width is a task's duration (tap to jump),
  ☁ tasks and review findings, and "why this milestone".
- The task timeline: done tasks folded with their duration, the current task with a live
  "now" line, test command, "done when", files and result.
- Earlier milestones as foldable cards.

### Settings
The ⚙ tab. Choose planner, worker, cloud worker (on / off / cloud only), local models for dsh and
Hermes, DeepSeek models, cloud thinking level, max ☁ tasks per milestone, reviews, worker
timeout and when a long task pushes. Then press **Gem** (save).

- Presets: **Kun lokalt** (local only), **Standard**, **Maks kvalitet** (max quality).
- The model picker shows context size, parameters, size on disk, whether the model is in
  memory, an estimate of how much of it fits on the GPU, and measured pass rate and speed.
- Saved in `<project>/.orch/settings.json` (not in git). The orchestrator notices the change
  between two tasks and restarts itself with it; the running task finishes first. Settings on
  the page win over `run` flags. "Nulstil" resets to defaults.
- Cards for **system** (GPU, VRAM, RAM, loaded models, DeepSeek balance), **models in
  practice** (pass rate, tokens/s, cost per task – counted from the logs), **DeepSeek spend**
  (today, month, per milestone, per project) and **push** choices.

## Questions

When the orchestrator needs you, a sheet slides up with a header that depends on the
question type (approve new milestone, milestone done, stuck, suspicious change …):

- One button per answer, each with a line explaining what it will do. Stop needs two taps.
- "📋 Hvad skete der" (what happened) – the log lines before the question.
- "🧾 Ændringer" (changes) – the git diff in question.
- A text field for your own answer (with suggestions, recent answers and dictation), which
  for a milestone means corrections to the plan.
- The sheet can be minimised to a pill and answered later. The tab title gets a ❓.

The answer goes the same way as the `svar` command.

## Several projects

Tap the project name at the top ("MyProject ▾"):

- **Status** per project: 🟢 running, ❓ waiting for you, ⏸ pausing after the task, ⏹ stopped,
  plus milestone, progress and when it was last active.
- **👁 Vis** (show) – view that project in all tabs. ⚙ settings apply to the project you view.
- **▶ Start** – starts `run` on that project in a new window on the PC. Only one project runs
  at a time: if another is running, the page offers to pause it first, and the new one starts
  by itself when the running task is committed ("⏳ X starts after Y"; **✕ Fortryd kø** cancels).
- **⏸ Pause / ▶ Fortryd pause** – pause or un-pause the selected project.

A project is listed once you run `init` or `run` on it (`projects.json`, not in git).

## The shared, always-on page

The page also runs in the background (`pythonw.exe`, no window) and shows all projects when
nothing is running. `autostart.ps1` starts it when you log in to Windows. If a `run` already
owns the port, the shared page waits and takes over when the run ends. It can only start
`orchestrator.py run` on listed projects, and only with the key.

## Good to know

- The page reloads itself when `webview.py` changes (it waits if you're typing or have
  unsaved settings) and keeps the tab you were on.
- `ORCH_WEB=0` turns the page off, `ORCH_WEB_PORT` changes the port, and
  `ORCH_WEB_HOST=127.0.0.1` hides it from the home network (use with `tailscale serve`).
- It reads `.orch/logs/orchestrator.log` (a copy of the console), `.orch/QUESTION.json` and
  `.orch/RUN.json`.
