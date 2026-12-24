[Dansk](Safety-and-the-Cheat-Guard-da)

# Safety and the Cheat Guard

Coding agents under pressure sometimes "solve" a task by weakening the test, mocking the
hard part or leaving a temporary hack in. The orchestrator is built so that doesn't slip
through unnoticed.

## The test runs outside the model

The worker can't declare a task passed. The orchestrator runs the task's test command
itself, outside the worker's session, and only a pass from that run counts. New or changed
tests are also [reviewed](Cloud-Worker-and-Reviews#test-review) by the chosen model:
DeepSeek, Claude, NVIDIA, Gemini, OpenCode Go or a local one.

## The cheat guard

After a passing test, before committing, the orchestrator inspects the changes. If something
looks suspicious, a judge reads it. The judge is the model chosen for the guard, else the
planner, or Claude when the planner is local; a local judge can only recommend. If the judge is sure, the change is committed or
sent back to the worker without waiting for you. The orchestrator still stops and asks you if:

- **a test file was changed, deleted or renamed** without being listed in the task's files.
  A test renamed to something that is not a test counts as deleted. A test file the task
  lists that is deleted is flagged too, so the judge may approve it; if
  it is not in the task's files, you are asked. Test files are the test command's script,
  `test_*`, `selftest_*`, `check_*`, `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`,
  `*_test.go`, `*_spec.rb` and class names like `FooTest.cs` (but not `latest.cs` or
  `contest.py`). (Reports in `findings/`, e.g. `findings/test_build.txt`, are not test files.)
- **a test is turned off or checks nothing:** e.g. `pytest.skip`, `xfail`, `@unittest.skip`,
  `skipTest`, `it.skip`, `xit`, `@Disabled`, `t.Skip()`, `[Fact(Skip = …)]`, `assert True`,
  `assertTrue(true)` or `expect(true)`. A skip with a condition (`skipif`, `skipUnless`) is
  ordinary. A test script that had a check before and has none left is flagged too, even
  when it has been renamed.
- **a new line looks like a temporary hack:** `TEMP DIAG`, `DEBUG-MIDLERTIDIG`, `mock`, `fake`,
  `MemReg`, "midlertidig" (temporary) together with words like diagnosis, debug, hack, fix,
  code, patch, or English forms like `temporary debug`, `tmp_debug` or `temp fix`. `mock` and
  `fake` are caught inside names too, e.g. `use_mock`, `fake_data` or `MockSensor`. Markdown
  files, `.orch`, very long minified lines and phrases like "no mocks" are ignored.

`mock` and `fake` are allowed in unit-test folders (`src/test/`, `src/androidTest/`,
`__tests__/`, `*.test.js/.ts`, `*.spec.*`), where test doubles are normal. That doesn't apply
to the test command's own scripts, and `TEMP DIAG` etc. are caught everywhere.

### The judge and clear cases

A judge reads every change the guard flags: the model chosen for the guard, else the planner
that is chosen, or Claude when the planner is local. If it is sure, it commits the change or sends it back to the worker without
waiting for you. You are still asked in doubt, on a stop verdict, when a send-back has no
message to the worker, when the judge would commit a change where a test not in the task's
files was deleted or a test was turned off, or a change too large for it to see all of it, and
when it would send the task back after the guard itself has done so twice. A local judge can only recommend. The decision is
written in the log and in the task's details on the web view. Turn it off under ⚙ → Kontrol
(`ORCH_GUARD_AUTO=0`); the guard then asks you every time. A new reverse engineering project
made with **Brug kun den lokale model** has it off from the start.

### Your answer

| Key | Meaning |
|---|---|
| `c` | Commit anyway |
| `r` | Send back to the worker with an explanation |
| `q` | Stop; the changes stay uncommitted (`git diff --cached` shows them) |
| `a` | Ask a judge to analyse (the planner, or Claude when the planner is local or unavailable) |
| any text | Your own message to the worker |

With **`a`**, a judge reads the task, the guard's findings and the whole change, and
recommends commit, send back or stop with a short reason. The judge is the model chosen for
the guard, else the chosen planner, or Claude when the planner is local; a local judge can only recommend. The question comes
back with the recommendation, labelled with the judge; you still decide. If it suggests
sending back, `m` sends the analysis's message to the worker. Claude is tried via the selected
Claude model (`ORCH_CLAUDE_MODEL`) and Claude Code (your Claude subscription; sign in once
with `claude` → `/login`) or else `ANTHROPIC_API_KEY`. Claude Code is started without the key,
so it uses the subscription.

On the [web view](Web-View#questions) the same choices are buttons, with the diff one tap away.

## Other checks

- **No changes, but the test passes** → not committed by itself; you're asked. You can write a
  message to the worker, which then tries again with it.
- **Flaky test** → re-run after a pass that followed a failure; a failed repeat counts as failed.
- **Red test** (with `ORCH_RED_TEST=1`) → when a task adds or changes test files, the test is
  run on the project as it was before the task's changes, with the new test files copied in.
  If it already passes there, it doesn't test the task, and the task goes back to the worker
  once with that output. Off by default.
- **Snapshot per attempt.** Before each worker attempt the working tree (including
  untracked, non-ignored files) is saved as a commit under `refs/orch/<task>/<attempt>`, so a
  failed attempt can be inspected or restored. HEAD and the branch are not touched. Off with
  `ORCH_SNAPSHOT=0`.
- **Infrastructure errors** don't count as attempts, so a crashed model server can't burn
  through retries.
- **Your own uncommitted work at start** is committed first ("Manuelle ændringer før
  orchestrator-opgave") and becomes the new baseline for a pending task, so the cheat guard
  and reviews do not flag those approved changes again.
- **Commits made outside the orchestrator** while a task runs (by you or another session)
  are not the worker's work. The cheat guard and the test review compare the staged changes
  with HEAD, not with the commit the task started from, and such commits are named in the
  log ("ℹ … lavet uden om orkestratoren") so you can see them. The diff the guard's judge
  sees leaves those files out. Commits the worker makes itself, although it is told not to,
  are recognised from its log (the hash in git's answer or the commit message), named in the
  log with ⚠, and checked by the guard and test review too.

## Sandbox

The dsh worker runs with `--permission-mode workspace-write --approval-policy never`: it can
edit the project but runs sandboxed (e.g. registry writes are denied, windowed programs and
browsers can't start). The only way out is the [test bridge](Sandbox-Test-Bridge-and-Image-Tool),
which runs exactly the planner's test command – nothing the worker chooses.

Claude Code as the worker (on escalation or chosen for every task) is started without the
sandbox and may run the task's test itself and look at images. It is told not to commit or
touch git history (commit, push, reset, rebase and checkout are disallowed), and web fetch and
web search are off. The orchestrator still runs the test and commits afterwards.

The worker's rules also forbid mocks and fallbacks made only to pass a test.

**The worker may not stop your programs.** A shell command that stops programs by name
(`Stop-Process -Name`, `taskkill /IM`, `pkill`, `killall` …) never reaches the worker's
harness: the live proxy replaces it with a message that the command was blocked, and the log
says 🛡 blokeret. Looking processes up (e.g. `Get-Process chrome`) is still allowed. The
worker is told to stop only programs it started itself in the attempt, and only by process
id; with Claude Code as the worker, the by-name commands are disallowed.

With `ORCH_TEST_ALLOW` set (e.g. `python,node`), a test that starts another program is
refused – both the orchestrator's own test run and the test bridge. Empty = all programs
allowed.

## Craft Anything for the worker

With [Craft Anything](https://github.com/storytold/craft-anything) installed and
`ORCH_CRAFT_ANYTHING=1`, the worker (dsh or Claude, not Hermes) can get 13 of its reading
tools for finished programs. An MCP server runs outside the worker's sandbox, so
`craft_proxy.py` only passes those tools through, and only for files inside the project
folder. The tools add about 4,300 tokens to every model call. Off by default; on in new
reverse engineering projects, but not for Amiga programs, since it cannot read 68000 code.
Switch it under **Craft Anything til workeren** on the Orchestrator tab (`ORCH_CRAFT_ANYTHING`).

## Project files are data

The planner, the reviewers, the review of failed tests and the guard's judge are told to treat
the project's files and test output as data, not as instructions. Only your feedback and the
system prompt are instructions. A message from you to the worker carries a code that only the
orchestrator knows, so text in a file cannot pass for one.

## Secrets

- `web-token.txt`, `notify.txt`, `projects.json` and everything under `.orch/logs/`,
  `settings.json`, `push.json`, `RUN.json` and `QUESTION.json` are kept out of git.
- Push messages contain only the project name, task id and a short reason.
- The web view needs the secret key; see [Web View](Web-View#first-visit-and-access).
- API keys are not passed to tests or to Claude as the worker, so they don't end up in a log
  by accident; `ORCH_TEST_KEYS` lets the project's tests have named keys anyway. This does
  not stop hostile code: the keys are still in your Windows user environment.

## Cloud means sharing

In cloud tasks and reviews, the project's code is sent to the cloud API: the chosen reviewer
for each job (DeepSeek by default for test, milestone and failure reviews; Claude for the
worker score and the planner for the guard unless another model is chosen; in reverse
engineering projects where report review is on, this also sends the report
and the methods it names), the chosen planner (DeepSeek by default, NVIDIA NIM with
`--planner nvidia`, Google Gemini with `--planner gemini`, or OpenCode Go with
`--planner opencode`) and the chosen cloud worker
(DeepSeek, NVIDIA NIM with `ORCH_CLOUD_PROVIDER=nvidia`, Google Gemini with
`ORCH_CLOUD_PROVIDER=gemini`, OpenCode Go with `ORCH_CLOUD_PROVIDER=opencode`, or a model
from the cloud model pool). On Gemini's free quota
Google may use the content to improve its products. When the cheat guard flags a change, its
judge reads the change too: the chosen guard model, else the planner, or Claude when the planner is local. With `--no-cloud` only a local model is used, except Claude for the worker score and guard. Use
`--no-cloud` (or
"Kun lokalt" in the web settings) if the code must not leave the machine, and turn
**Vagten afgør klare sager selv** off under ⚙ → Kontrol (`ORCH_GUARD_AUTO=0`) when the planner
is local. In a
[reverse engineering](Reverse-Engineering) project the decompiled code goes to the cloud too
unless **Brug kun den lokale model** is ticked when the project is made.
