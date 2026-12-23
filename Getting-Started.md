[Dansk](Getting-Started-da)

# Getting Started

## 1. Write a goal file

Put a goal file in your project, e.g. `mål.md` ("mål" is Danish for goal; any name works).
It says what the project should do, the fixed constraints, the folder layout, the rough
phases and how things can be tested. See [Writing a Goal File](Writing-a-Goal-File).

## 2. Initialise the project

```powershell
python orchestrator.py init C:\path\to\project --goal-file C:\path\to\project\mål.md
```

This creates `C:\path\to\project\.orch\` with the goal and an empty plan. If you already
finished some milestones without the orchestrator, add `--offset N` so numbering continues
(M3, M4 …).

## 3. Start

```powershell
python orchestrator.py run C:\path\to\project
```

`run` prints links to the [web view](Web-View) (one of them contains the secret key – open it
once on your phone). The planner then proposes the first milestone.

## 4. Approve the milestone

You see the milestone's 2–8 tasks: a prompt, the files each may touch, a test command and a
"done when". Tasks marked ☁ will run on the [cloud worker](Cloud-Worker-and-Reviews).

- **yes** – start working
- **stop** – quit for now
- **anything else** – your corrections; the planner plans again with them
  (e.g. "split T3 in two" or "M1.T2 locally")

You can answer in the terminal or with the buttons on the web page.

![Plan tab on a phone](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-plan-tasks.png)

## 5. Let it work

For each task the orchestrator starts a worker with an empty context, waits, runs the task's
test itself, reviews new tests, checks for cheating and commits. When the milestone is done,
it reviews the whole diff, writes a section in `analyse.md` and the changed parts of
`HANDOVER.md`, and asks before planning the next milestone. Details: [How It Works](How-It-Works).

Follow along on the [web view](Web-View) or in the terminal ([Live View and Monitoring](Live-View-and-Monitoring)).
Set up [push notifications](Push-Notifications) so your phone buzzes when it needs you.

## 6. Stop and continue

```powershell
python orchestrator.py pause C:\path\to\project
```

It finishes the current task, commits and stops (also available as **⏸ Pause** on the web
page). Ctrl+C stops immediately; an attempt interrupted this way doesn't count. Either way,
`run` continues where it left off – all state is in `.orch\plan.json`.

## Files the orchestrator writes in your project

```
<project>/
├── HANDOVER.md          # status for the next milestone (planner)
├── analyse.md           # documentation per milestone (planner)
└── .orch/
    ├── plan.json        # milestones, tasks, status, attempts
    ├── settings.json    # web-page settings (not in git)
    ├── push.json        # push choices (not in git)
    ├── USER_NOTE.txt    # standing instructions from the web view (not in git)
    ├── RUN.json         # is it running? (not in git)
    ├── RUN.lock         # one run at a time per project (not in git)
    ├── QUESTION.json    # pending question (not in git)
    ├── WISHES.json      # feature wishes from you (not in git)
    ├── NOTICES.json     # important messages shown in the web view
    └── logs/            # prompts, replies, tests, reviews, costs (not in git)
```
