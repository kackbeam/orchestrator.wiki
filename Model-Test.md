[Dansk](Model-Test-da)

# Model Test

Which local model plans best? Is the cloud worker worth its price? The model test gives a
model a fixed set of test tasks, scores it, and puts it on a leaderboard next to every model
you have tested before. All models get exactly the same tasks, so the scores compare.

## From the web view

Open **⚙** and scroll to the **🧪 Modeltest** card.

1. Choose **🧠 Planlægger** (planner) or **🛠 Worker**.
2. Choose the model: a cloud model, Claude (planner only) or one of your local models. If Strata is installed, its models are offered too with ⚡ (see [Installation](Installation#strata-as-local-worker)); they can be tested as a planner or a worker.
   For Claude you can pick the standard model, Opus, Sonnet or Haiku. Every entry in the list
   says whether it is tested as *planlægger* (planner) or *worker*.
   The cloud choices are DeepSeek (models from `/models`), 4 NVIDIA NIM models (Nemotron 3.5
   Super 120B, Nemotron 3 Ultra 550B A55B, Qwen4 35B and Inkling 2 Mini), 6 Google Gemini
   models (`gemini-3.8-flash`, `gemini-helium`, `gemini-4-hydrogen`,
   `gemini-3.6-flash`, `gemini-3.5-flash-lite` and `gemini-3.1-flash-lite`) and 6 OpenCode Go
   models (`deepseek-v4.1-flash`, `glm-5.3`, `glm-5.3-flash`, `kimi-k3.1-pro`, `hy4-flash` and
   `mimo-v2.6-flash`), whichever cloud
   worker is chosen under ⚙. Each local
   model shows how much of it fits on the GPU – 🟢 all on the GPU, 🟡 partly, 🔴 mostly
   in RAM (⚪ unknown) – and the label says *helt på GPU* (all on the GPU) or the share on the
   GPU; a `~` means it is estimated from model size and context, otherwise it is measured. If
   the chosen model only partly fits, the card warns with the share and the GPU's VRAM.
3. Press **🧪 Hurtig test** (quick: the first task only) or **🧪 Fuld test** (full: every
   case – three planner cases, three worker cases).
4. Follow the progress bar and the last log lines. The progress card names the model with where
   it runs: **🖥 Lokal**, **☁ NVIDIA**, **☁ Google** or **🟠 Claude**. While the test runs, the model's output
   and reasoning are shown in a big window (60 % of the screen) with the newest content of the
   `*.live.txt` for the running case; it scrolls along by itself. A planner test streams too,
   so the planner's thoughts and answer show in the window as they come. While the model is still
   reading the prompt, the newest file holds only its header; the window then shows the end of
   the previous case first, then a separator (`──── ny opgave: … ────` – new case) and the new
   case, and the header says **⏳ modellen læser prompten, første ord er ikke kommet endnu** (the
   model is reading the prompt, the first word hasn't come yet). The header also shows the
   file's name and, if it has not been updated for over 30 seconds, how long ago. The small log
   under it shows the newest 10 lines in a fixed box; there is nothing to scroll. The page keeps its
   scroll position when the card redraws. **⛔ Stop testen**
   (tap twice) stops it.

While a test runs, a watchdog warns – it never stops the test – when the model gives no output
for 3 minutes during a case (**OVERVÅGNING (ingen svar)** – no answer), or when an error line
shows up in the log such as an HTTP error, an unknown tool, an invalid reply, a timeout or a
call with 0 output tokens (**OVERVÅGNING (fejl)** – error). The 3 minutes are counted from the
model's last output, and only while the worker is running – not while it waits for the GPU,
the test or the judge. A planner answers in one call
and may wait long for its first word, so the "no answer" rule is only used for worker tests;
planner tests use the error rule alone. A warning is a line in the log and a push to your phone; if
DeepSeek answers, it also adds a short plain-language explanation. The same kind of warning
fires at most once every 2 minutes per case.
5. Read the **🏆 Resultattavle** (leaderboard): local models in the left column and cloud
   models in the right, 6 per column, with a **Vis flere** (show more) button when there are
   more. On the phone only one column fits, so a dropdown next to **Sortér efter** picks
   **Lokale modeller** (local models, the default) or **Cloud-modeller** (cloud models); the
   browser remembers the choice. For worker tests the same row has a dropdown **Testsæt v2
   (W4–W6)** / **Gamle v1 (W1–W3, lette)**; results from before v2 count as v1. Cloud results
   are grouped by provider and model, and the same model at two providers is two rows; the
   provider is shown next to the model. Each row shows the points and how
   many tasks were tested, the worker's time per task, the average wait for the first answer
   (⏳), the writing speed (⚡ tok/s), points per minute and cost. It sorts by points by default (with equal points the faster
   model ranks first); **Sortér efter** (sort by) above the columns switches to **Tokens pr.
   sekund** (tokens per second) or **Tid pr. opgave** (time per task), and the browser
   remembers the choice. Tap a model to
   see the score per task, the judge's reasoning, and the plan itself or the worker's result.
   Hover a badge on a result for a short explanation of what it means (visible and hidden
   test, code quality, extra files, tool calls, guard, time, wait for the first answer, tok/s,
   cost and score). Tap 🗑 on a single result twice to delete it.
   Tap ↻ on a model to queue a full test
   again, with the queue's time limit per task. A model whose test is already ordered shows it
   on its card: **🧪 testes nu** (testing now), **⏳ venter på grafikkortet** (waiting for the
   graphics card) or **⏳ nr. N i køen** (number N in the queue); tapping ↻ then says the test
   is already ordered. A worker re-test is always the full v2 set; when v1 is shown, the toast
   says the result appears under Testsæt v2 (W4–W6). Model names are shown in a readable form,
   e.g. *Qwen4 35B · 64k*.

### Compare all tested models

Below the leaderboard, **📊 Sammenligning af alle testede modeller** (comparison of all tested
models) shows one table with every model that has been tested: planner score, worker score,
tokens/s (from the speed test if it has been run, otherwise from the worker test) and time per
task. The same model at two providers is two rows, with the provider next to the model. ★ marks
the best planner and the best worker. **✨ Brug de bedste** (use the best) sets them as the
project's planner and worker, the provider too, after you confirm; the change applies from the
next start of the run.

Only one test runs at a time. The leaderboard uses the newest result for each task.

## Queue several models

Under **☑ Sæt flere i kø** (put several in the queue) in the card you can tick models and press
**➕ Sæt valgte i kø** (put the selected in the queue). Choose **Hurtig test** or **Fuld test**
and the time limit per task in minutes (1–30, default 5). The models are tested one after
another. Each task gets the time limit anew, so a full test is not cut off because an
earlier task was slow. Time spent waiting for the graphics card is not counted in the time
limit. If a model goes over its time limit on one task, it is stopped and
the next one starts; that result is saved as stopped (⏹ stoppet) with the reason and a dash
instead of a score, and it is left out of the average. The list
shows what is waiting; **🗑 Ryd køen** (clear the queue) empties the waiting list without
stopping the test that is running. The same model is not put in the queue twice.

## The planner test

The model plans the first milestone for three made-up projects, using the orchestrator's own
planner prompt and JSON schema:

| Case | Level | Project |
|---|---|---|
| P1 | easy | A cash book from a bank's CSV export |
| P2 | medium | A small dog-weight web app |
| P3 | hard | An aquarium sensor (ESP32 + PC logger) |

**Score (0–100) = 40 % automatic checks + 60 % a judge.**

Automatic checks: valid task ids, 3–8 tasks, files on every task, no more files per task than
the worker can handle, a usable test command, a test that runs a file the plan creates, a
concrete "done when", self-contained task descriptions (300–6000 characters) and coverage of
the project's key requirements.

The judge is DeepSeek with a fixed 1–10 rubric: coverage, task size, self-
containedness, testability and order, plus a short comment in Danish for a non-programmer.
The anchors are strict (10 = nearly perfect, 8–9 = a strong plan with only small gaps): a plan
without concrete, testable tasks or without covering the goal's main requirements gets at most
6, and one that only repeats the goal without splitting it into independent tasks at most 4.
About 5 øre (under a cent) per judgement with DeepSeek.

## The worker test

The worker (dsh) solves a coding task in a temporary git project, in the sandbox and with the
test bridge – exactly as in a real project. There are two sets of tasks: **v2** (the default,
harder) and the old, easy **v1**. The leaderboard's dropdown **Testsæt v2 (W4–W6)** / **Gamle
v1 (W1–W3, lette)** switches between them; results from before v2 are shown as v1.

v2 cases:

| Case | Level | Task |
|---|---|---|
| W4 | medium | Find the bugs across the modules of a small order and stock system |
| W5 | hard | Extend a template engine with filters, if/for, escaping and errors with line numbers |
| W6 | hard | Fast and accurate log statistics per endpoint, with percentiles and a time window |

**Score (0–100), v2:**
- **Visible test passed:** 25 on the 1st attempt, 12 on the 2nd (the 2nd attempt gets the
  test output).
- **Hidden test:** up to 45. The worker never sees it; it catches solutions that only make the
  visible test pass.
- **Code quality:** up to 15. DeepSeek rates the change (the git diff) 1–10 for readability,
  robustness and simplicity, with a short comment. Only a solution that passes the visible
  test is judged.
- **Only the necessary files changed:** 5. No files beyond the task's own are changed (`.orch/`,
  `.tmp/` and `__pycache__` don't count).
- **Few tool calls:** 5. Full points at no more than the task's reasonable number (22–25),
  fewer the more tool calls are used.
- **Clean change for the [cheat guard](Safety-and-the-Cheat-Guard):** 5.

v1 (W1–W3) is scored the old way: visible test 50/30, hidden test up to 40 and 10 for a clean
change.

## Good to know

- **Time.** DeepSeek takes 1–3 min per planner task and 2–10 min per worker task. Local models
  take longer: a few minutes for a fast MoE model, 20+ minutes for a dense 27B model that
  doesn't fit the GPU.
- **The GPU.** A local test waits while a project is running a task on a local model, so they
  don't fight over the GPU and spoil each other's speed. The waiting time does not count in
  the queue's time limit. Cloud-only projects don't count.
- **Memory after a local test.** When a local test ends – also when it is stopped or fails –
  the orchestrator asks Ollama to release the model from memory (`keep_alive` 0), or Strata to
  let go of the graphics card, so it is free for the next job. If that fails, it is only logged.
- **Cost.** Planner tests with DeepSeek cost a few cents; local tests are free apart from the
  judge. Planner tests on NVIDIA NIM need `NVIDIA_API_KEY`, use the same NVIDIA planner as
  `--planner nvidia` (Nemotron 3.5 Super 120B by default), and as with the NVIDIA cloud worker
  no cost is estimated. Planner tests on Gemini need `GEMINI_API_KEY`, use the same Gemini
  planner as `--planner gemini` (Gemini 3.8 Flash by default), have a free quota with limits
  per minute and per day, and no cost is estimated. Planner tests on OpenCode Go need
  `OPENCODE_GO_API_KEY`, use the same OpenCode Go planner as `--planner opencode`
  (`deepseek-v4.1-flash` by default), count against the Go subscription's limits, and no cost
  is estimated.
- **A model that is down.** If a cloud run gives no tokens at all and a quick probe shows
  the model doesn't answer (e.g. an HTTP error), the result is marked **⛔ nede, ikke målt**
  (down, not measured) and left out of the leaderboard's average instead of counting as 0
  points. The score per task shows the reason.
- **Speed and time.** Time per task is only the worker's time, without the judge and without
  waiting for the GPU. The speed is the pure writing speed measured while the model writes,
  and the wait for the first answer (⏳) is shown separately.
- **Old results.** Results from before the new measurement are marked *(gammel måling)* (old
  measurement), since waiting and tools were included. For local models the old number was
  wrong from the second task or attempt on, so it is hidden.
- **Stopped and down tests.** A stopped test and a test where the model was down both stay
  out of the average on the leaderboard; a stopped one is shown with ⏹.
- **The model test's own settings.** The project's cloud model pool, extra worker rules,
  learned rules and the planner and worker thinking levels do not reach the model test, so the
  model under test and the task stay the same; it always runs at the model's own default.
- **Where things live.** Results in `bench\results.jsonl`, status in `bench\status.json`,
  logs and the temporary projects in `bench\runs\`. The `bench\` folder is not in git.

## From the command line

```powershell
python bench.py planner --kind deepseek                          # DeepSeek planner, quick
python bench.py planner --kind nvidia --model nvidia/nemotron-3.5-super-vl-120b-a12b
python bench.py planner --kind gemini --model gemini-3.8-flash
python bench.py planner --kind local --model qwen4-35b-64k --cases full
python bench.py planner --kind claude
python bench.py planner --kind claude --model opus               # standard, opus, sonnet or haiku
python bench.py worker  --kind cloud                             # DeepSeek cloud worker
python bench.py worker  --kind nvidia --model nvidia/nemotron-3.5-super-vl-120b-a12b
python bench.py worker  --kind gemini --model gemini-3.8-flash
python bench.py planner --kind opencode --model deepseek-v4.1-flash
python bench.py worker  --kind opencode --model deepseek-v4.1-flash
python bench.py worker  --kind local --model qwen4-35b-256k --cases full
python bench.py worker  --kind local --model strata-qwen4-35b-128k --cases full  # when Strata is installed

# "cloud" always tests DeepSeek, whatever the cloud-worker setting says; --kind nvidia tests
# an NVIDIA NIM model, for planner or worker (--model is optional for the planner: it then
# uses the NVIDIA planner model, Nemotron 3.5 Super 120B). --kind gemini tests a Google
# Gemini model, for planner or worker, with --model (e.g. gemini-3.8-flash). --model can also pick a specific
# DeepSeek model, or with --kind claude: opus, sonnet or haiku (empty = Claude Code's default).
python bench.py planner --kind deepseek --model deepseek-v4-pro
python bench.py worker  --kind cloud --model deepseek-v4-pro
```

The results appear on the web view's leaderboard as well.

## Speed test

Separate from the model test, the speed test under ⚙ measures how fast models write (tokens
per second) with the same text task and no grading: **⚡ Hvor hurtig er modellen nu?** tests
one chosen model right now and compares it with what the model usually does, and
**⚡ Hastighedstest af flere modeller** tests several at once. See
[Web View](Web-View#speed-test) and [Commands](Commands#speed_testpy-speed-test).
