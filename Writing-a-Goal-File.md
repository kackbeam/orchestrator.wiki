[Dansk](Writing-a-Goal-File-da)

# Writing a Goal File

The goal file is the most important input. The planner re-reads it before every milestone,
so everything that should hold for the whole project belongs here. Vague goals give vague
milestones.

## What a good goal contains

| Section | Why |
|---|---|
| **Goal** | What the project should do, in a few sentences. The planner measures every milestone against it. |
| **Fixed constraints** | Language, framework, versions, what must not change, what needs your yes (e.g. "never change the public API without asking"). |
| **Folder structure** | Where code, tests and tools go. Workers only touch the files their task lists. |
| **Phases** | The rough order. The planner turns phases into milestones, one at a time. |
| **Test environment and limits** | What can be tested automatically, and what can't (hardware, a TV, a phone). Tests are how the orchestrator decides a task is done. |
| **Your rules** | E.g. "commit per step", "document in analyse.md", "no downloads", "ask before deleting data". |

## Tips

- **Make "done" testable.** Each task needs a test command the orchestrator can run on its own.
  If something can only be checked by a human, say so – the planner will plan a check script
  plus a question to you instead.
- **Say what is out of scope.** Otherwise a helpful model may build it.
- **Name the order of risk.** "First prove X works at all, then build the rest" keeps early
  milestones small and cheap.
- **Keep it current.** You can edit the goal file between milestones; the planner reads it
  again before the next one. `HANDOVER.md` and `analyse.md` carry what actually happened.
- **Mention the sandbox.** dsh workers run sandboxed: browsers, emulators and windowed
  programs can't start there. Tests that need them go through the
  [test bridge](Sandbox-Test-Bridge-and-Image-Tool).

## Skeleton

```markdown
# Goal
A small web app that ... It must run on ... for ...

# Fixed constraints
- Python 3.12, no external packages
- Do not change files under vendor/
- Ask me before changing the database format

# Folder structure
src/  – application code
tests/ – test_*.py, run with python -m pytest
tools/ – helper scripts

# Phases
1. Core data model and file format, with round-trip tests
2. Command line interface
3. Web UI
4. Packaging

# Testing
- Everything in src/ is testable with pytest
- The web UI is checked with a headless browser via the test bridge
- Real-device testing is done by me; plan a checklist for it

# My rules
- One commit per task
- Document each milestone in analyse.md
```

A real (Danish) example is in [`examples/mål-eksempel.md`](https://github.com/kackbeam/orchestrator/blob/main/examples/m%C3%A5l-eksempel.md).
