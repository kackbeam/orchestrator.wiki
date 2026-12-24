[Dansk](Cloud-Worker-and-Reviews-da)

# Cloud Worker and Reviews

Most tasks can run on a local model. The hardest ones – and reviews – go to a cloud API.
With Claude Code as the worker for every task (`--worker claude`), the cloud worker is off:
the milestone and failure reviews use DeepSeek by default (if `DEEPSEEK_API_KEY` is set and
reviews are on), the worker score uses Claude and the guard uses the planner, and each job
can be given a model of its own; the test review can use Claude, NVIDIA, Gemini or a local
model instead.

## Cloud provider

The cloud worker speaks an OpenAI-compatible API. DeepSeek is the default; the cloud worker
can run on NVIDIA NIM instead (`https://integrate.api.nvidia.com/v1`, key in
`NVIDIA_API_KEY`), chosen with `ORCH_CLOUD_PROVIDER=nvidia`, on Google Gemini
(`https://generativelanguage.googleapis.com/v1beta/openai`, key in `GEMINI_API_KEY`),
chosen with `ORCH_CLOUD_PROVIDER=gemini`, or on OpenCode Go
(`https://opencode.ai/inference/go/openai/v1`, key in `OPENCODE_GO_API_KEY`), chosen with
`ORCH_CLOUD_PROVIDER=opencode`, all also under ⚙ in the web view. Gemini's free
tier allows few calls a minute: at the minute limit the call waits as long as Google asks
(at most 3 pauses per call), and when the day's quota is used up the cloud worker and the
test review move on to DeepSeek. Milestone and failure reviews stay on DeepSeek by default
(another model can be chosen for each); the test
review can use Claude, NVIDIA, Gemini, OpenCode Go or a local model (see [Test review](#test-review)). The
planner can also run on NVIDIA NIM (`--planner nvidia`), Gemini (`--planner gemini`) or
OpenCode Go (`--planner opencode`); an OpenCode Go planner lets DeepSeek plan while the Go
limit is reached. An unknown provider needs an explicit
`ORCH_CLOUD_BASE_URL` and `ORCH_CLOUD_API_KEY_ENV`.

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_CLOUD_PROVIDER` | `deepseek` | The cloud worker's API: `deepseek`, `nvidia` (NVIDIA NIM), `gemini` (Google Gemini) or `opencode` (OpenCode Go) |
| `ORCH_CLOUD_BASE_URL` | by provider | The API's base URL (no trailing `/`) |
| `ORCH_CLOUD_API_KEY` | | The key directly, instead of the environment variable |
| `ORCH_CLOUD_API_KEY_ENV` | by provider | Variable holding the key (`DEEPSEEK_API_KEY` / `NVIDIA_API_KEY` / `GEMINI_API_KEY` / `OPENCODE_GO_API_KEY`) |
| `ORCH_NO_FALLBACK` | | `1`: no automatic switch from NVIDIA, Gemini or OpenCode Go to DeepSeek when they are down, Gemini's daily quota is used up or the Go limit is reached, no OpenCode Go planner fallback to DeepSeek, and a task stays on a cloud model that is too slow |
| `ORCH_SLOW_WAIT_S` | 60 | A cloud model that waits at least this many seconds before its first output, four calls in a row, moves the task to another model. `0` = never |
| `ORCH_STALL_S` | 300 | A cloud call that has given nothing new for this many seconds is stopped and asked again by the live proxy; twice in a row, the task moves to another model. `0` = never |
| `ORCH_CLOUD_MODEL` | `deepseek-flash` (DeepSeek) / `nvidia/nemotron-3.5-super-vl-120b-a12b` (NVIDIA) / `gemini-3.8-flash` (Gemini) / `deepseek-v4.1-flash` (OpenCode Go) | The cloud worker's model |
| `ORCH_CLOUD_MAX_TOKENS` | 131072 (DeepSeek) / 65536 | Max output tokens per call. The cloud worker gets at most 65536 of them, so dsh keeps more of the context for the task; setting the variable yourself applies to the worker too |

Values that only exist in the Windows user environment are read from the registry and copied
into the environment, so the dsh child gets the key too. A DeepSeek key must start with `sk-`.
Saved model names from another provider (e.g. `deepseek-flash` or `gemini-helium`) are
ignored after a switch: the run logs a warning and uses the provider's default model – pick
the new model under ⚙; for NVIDIA the page offers 4 models:
Nemotron 3.5 Super 120B (`nvidia/nemotron-3.5-super-vl-120b-a12b`; the default),
Nemotron 3 Ultra 550B A55B (`nvidia/nemotron-3-ultra-550b-a55b`), `qwen/qwen4-35b-a3b`
and `thinkingmachines/inkling-2-mini`. For Gemini it
offers 6 models, with Gemini 3.8 Flash (`gemini-3.8-flash`) as the default: `gemini-helium`,
`gemini-4-hydrogen`, `gemini-3.6-flash`, `gemini-3.5-flash-lite` and
`gemini-3.1-flash-lite`. For OpenCode Go it offers 6 models, with `deepseek-v4.1-flash` as
the default: `glm-5.3`, `glm-5.3-flash`, `kimi-k3.1-pro`, `hy4-flash` and `mimo-v2.6-flash`.
`python
orchestrator.py doctor` prints the provider, its base URL and whether the key is set.

### Automatic fallback to DeepSeek

If the cloud worker is set to NVIDIA, Gemini or OpenCode Go and the provider refuses a probe
(e.g. a DEGRADED function, Gemini's daily quota used up, or the Go limit reached) or two
attempts in a row fail to get going, the cloud worker switches to DeepSeek for the rest of
the run and sends a push. The saved settings are not changed. `ORCH_NO_FALLBACK=1` turns it
off. An OpenCode Go planner likewise lets DeepSeek plan while the Go limit is reached.

### Cloud model pool

Under **Cloud-modelpulje** on the Orchestrator tab you can put cloud models (NVIDIA NIM,
Google Gemini, OpenCode Go and DeepSeek) in a pool. For each cloud attempt the orchestrator picks the best usable model in
it: models that are not down first, by their score from the model test rounded to the
nearest 5 points (the newest result per task, from v2 if the model has any, without stopped
or down tests), and a slow model last. At equal score a model that costs nothing extra
(NVIDIA, Gemini or OpenCode Go) beats paid DeepSeek; an untested model ranks lowest. A model that fails (or fails a probe) is skipped
for 30 minutes (`ORCH_POOL_DOWN_MIN`), and a model measured slower than 8 tokens/s
(`ORCH_POOL_MIN_TPS`) counts as slow. Switching to another model makes a new proxy and
patch, as the automatic fallback does. An empty pool, or one where every model is down,
keeps the old behaviour: the selected cloud model.

The list shows each model's test score, speed and state – **klar**, **langsom** or **nede**
(ready, slow or down) – and lets you move, remove or add models (at most 20). The state is
saved in `.orch/cloud_health.json`.

### A cloud model that is too slow

If the cloud model makes the worker wait at least `ORCH_SLOW_WAIT_S` (60) seconds for the
first output, four calls in a row, the task moves to another model. The attempt does not
count. The order is another free model from the cloud model pool, then a local model (local
Strata with cloud only, otherwise the local worker model), then a paid model from the pool,
and only last DeepSeek. `ORCH_NO_FALLBACK=1` keeps the task on the slow model, and when the
daily budget is used up no paid model is used. A slow model is skipped in the pool for
`ORCH_POOL_DOWN_MIN` (30) minutes, and when the task moves to a local model, new cloud tasks
start on the local model for the same time. A task is moved at most 3 times.
`ORCH_SLOW_WAIT_S=0` turns it off. If there is no other model, the run logs it and sends one
push.

### A cloud call that stops in the middle

When a cloud call gives nothing new for `ORCH_STALL_S` (300) seconds, the live proxy stops
it. If the answer is already complete but the stream was not closed, it ends normally. Otherwise
it asks again inside the same answer to the worker when it is safe – no half tool call or half
event has gone to the worker; otherwise the worker gets an error and tries again itself. The
time counts from the last new word, so keep-alive comments from the server do not reset it. An
answer that ends resets the count. When it happens twice in a row, the task moves to another
model as for a slow cloud model. `ORCH_STALL_S=0` turns it off; a local model is never watched
this way.

### A cloud model whose quota is used up

If a cloud task's model answers with an HTTP 429 quota error (in dsh's final event, or
`dsh: QUOTA:` in its output), the model's quota is used up. OpenCode Go's usage limit
(`UsageLimitError`) and an ended subscription (`EntitlementError`) count the same way. The attempt does not count, and
the task moves on to another model: first another model from the cloud model pool (the used-up
model is marked down and skipped there), otherwise DeepSeek. The log says *kvoten er brugt op:
forsøget tæller ikke, og opgaven går videre på en anden model* (the quota is used up: the
attempt does not count and the task moves on to another model). A task is moved at most 3
times, and `ORCH_NO_FALLBACK=1` keeps it where it is. If the worker had already changed files,
the next attempt is told to continue from the uncommitted changes. A push message says which
model ran out of quota and what it switched to, or that there was no other model to switch
to; it is also shown in the web view's bottom bar.

## Cloud worker

Two kinds of tasks run on the cloud model (DeepSeek `deepseek-flash` by default, thinking on),
in the same dsh sandbox and with the same rules as local tasks:

- **☁ tasks.** The planner marks at most `ORCH_CLOUD_MAX` (4) tasks per milestone as the
  hardest or most important. They show ☁ when you approve the milestone; write e.g.
  "M5.T2 lokalt" (locally) as a correction to change it.
- **Escalation.** When the local model has failed a task twice, DeepSeek takes over (at most
  2 attempts) and builds on the uncommitted changes. Separately, Claude Code can take over as
  worker after repeated failures (default 3) – see
  [How It Works](How-It-Works#when-a-task-fails).

The project's code is sent to the cloud provider in those tasks. The key is the worker
provider's own ([above](#cloud-provider)). Your own dsh configuration is not changed – the
orchestrator writes its
own `.orch\logs\dsh-cloud.patch.yml`. The live view works for cloud tasks too.

| Setting | Meaning |
|---|---|
| `--no-cloud` | Everything local; no cloud worker, no reviews. |
| `--cloud-only` / `ORCH_CLOUD_ONLY=1` | Every task on the cloud worker; the local model isn't used by the worker, all tasks are ☁, no escalation. If the cloud worker can't start (e.g. no key), it stops instead of falling back. |
| `ORCH_CLOUD_MAX` | ☁ tasks per milestone (default 4). |
| `ORCH_WORKER_EFFORT` | How much the worker thinks: `off`, `low`, `medium`, `high`, `max` (⚙ → Worker-tænkning). Works with the cloud models too; a model without the level uses its nearest one, and if the provider refuses it, the cloud worker uses its own default. A lower level does not apply to hard tasks handed on to the cloud or Claude. Empty = the model's own default. The old name `ORCH_CLOUD_EFFORT` still works |
| `ORCH_CLOUD_MODEL` | Another model (e.g. `deepseek-v4-pro`, more expensive). |
| `ORCH_CLOUD_CONTEXT_K` | Context dsh plans for (default 256k; the model can do more, the limit keeps cost down). |

All of these can also be set under ⚙ in the [web view](Web-View#settings). The cloud button
at the top of ⚙ chooses when the cloud is used (cloud only, on failure or off) and which
cloud model.

## Reviews

When the cloud worker is enabled, DeepSeek also reviews. These are plain API calls – a review
can't change anything in the project. The test review can use Claude, NVIDIA, Gemini or a local
model instead, and a local model also works with `--no-cloud`.

Each review job can be given a model of its own: the test and report review, the milestone
review, the failure review (which also helps a worker going in circles), the worker score and
the guard's judge. Click its line at the left of the header on a wide screen, or choose under
⚙ → Kontrol. A choice is `provider` or `provider:model`: `deepseek`, `claude` (with `opus`,
`sonnet` or `haiku`), `nvidia`, `gemini`, `opencode` or `local` (with an Ollama model). Without a choice
everything is as before. A choice is saved at once and used from the next task; a line whose
reviewer has changed since shows the coming choice in amber with →. With `--no-cloud` only a
local model is used, except that Claude may still grade the worker and judge for the guard,
as when nothing is chosen. The failed-test reviewer cannot be local: it runs while the worker
works, and the worker's model has the graphics card. If a chosen model does not answer,
DeepSeek takes over the review, except when the chosen model is local; the worker score is
then calculated if no judge answers, and the guard asks the planner and then Claude. A local
guard judge only gives a recommendation.

### Test review
If a task writes or changes a test (the test command's script, or `test_*`, `selftest_*`,
`check_*`, `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`, `*_test.go` or a class like
`FooTest.cs`), the test is reviewed as soon as it passes, while the worker is still on
the task: does it really test "done when"? Could it pass while the code doesn't work? Is it
flaky? Are there leftovers of diagnostics? A finding must say when the problem happens – the input, state or change and what then goes wrong; without that it only counts as minor. Important findings about the program go straight to
the worker in the same session (the test bridge then exits with code 4), so it can fix the
test and run again. At the end of the task it is sent back at most twice: first with all the
important findings, and once more with only the findings that are still not solved after the
worker's fix; findings that are new then wait for the milestone review. Findings about how
documentation is tested are only noted. The review is told the user's messages to the worker.
Off with `ORCH_REVIEW_TESTS=0`.

DeepSeek does it by default. `ORCH_TEST_REVIEW_DEEPSEEK_MODEL` picks another DeepSeek model
for the test review; empty = the planner's DeepSeek model. Under ⚙ → Kontrol, or with
`ORCH_TEST_REVIEWER`, you pick
`claude`, `nvidia`, `gemini`, `opencode` or `local` instead (`nvidia`, `gemini` and
`opencode` fall back to DeepSeek when they are down, Gemini's daily quota is used up or the
Go limit is reached, unless `ORCH_NO_FALLBACK` is set;
`claude` runs on your Claude subscription only, with `opus`, `sonnet` or `haiku` from
`ORCH_TEST_REVIEW_CLAUDE_MODEL` (default `sonnet`), and falls back to DeepSeek when Claude does
not answer; it is off with `--no-cloud`; `local` works also with `--no-cloud`). If the worker runs on Strata, Strata answers the local test review
too while it has the graphics card. Waiting for the review does not count in the worker's time limit.

### Report review
In a reverse engineering project whose program is analysed as source code, the analysis
reports are reviewed too when `ORCH_REVIEW_REPORTS=1`. The project's `tests/check_report.py`
only proves that a quoted piece of code exists, not that the explanation is right: here the
report and the methods it names are sent to the same reviewer as the test review, which
checks whether a statement contradicts the code shown, is unsupported, or leaves out a point
the task asks for. Only files under `work/source` are sent. A report with no code to compare
with is not sent, and at most 3 reports per task are reviewed. For a program analysed as
machine code there is no source code to compare with either, so the review is skipped, and
the run says so at start.

Important findings go straight to the worker in the same session (the test bridge exits with
code 4), and the task is sent back once at most. The worker may stand by a sentence in the
report: if the code shows the report is right, it leaves the sentence and writes why in its
result. A finding whose quoted code is not in what was sent is only noted. Off by default; a
new reverse engineering project that may use the cloud turns it on (`review_reports` in its
settings), and **Brug kun den lokale model** (only the local model) keeps it off.

### Milestone review
When the milestone's last task passes, the whole milestone diff is reviewed by DeepSeek by default, or the chosen milestone reviewer (`ORCH_MILESTONE_REVIEWER`); if it does not answer, DeepSeek takes over unless it is a local model. The reviewer must say when a finding happens; without a concrete scenario it only counts as minor. After the diff it gets the changed files in full, as far as there is room, to check a finding against the surrounding code. Findings are
shown before "plan next?", saved in `.orch\logs\review-M<n>.md`, included in the
documentation, and the important ones go to the planner so the next milestone starts by
fixing them. Findings in product code come first ("fix these first"). Findings that are only
about tests, reports or documentation are passed on separately: the planner may make at most
one task for all of them together, in a milestone that moves the overall goal forward, and
never a milestone just for them – they must not keep it from setting the goal as complete.
Off with `ORCH_REVIEW_MILESTONE=0`.

### Reviews of failed tests
When a test fails – one the worker asked for via the [test bridge](Sandbox-Test-Bridge-and-Image-Tool),
or the orchestrator's own run – the failure reviewer looks at the task, the output and the changes so far
(DeepSeek by default, `ORCH_FAIL_REVIEWER`; a local model cannot be chosen, and if the chosen model does not answer, DeepSeek takes over),
and sends its guess at the cause and next step back to the worker together with the result.
At most `ORCH_FAIL_REVIEWS` (3) per attempt; the same failure with the same changes is
reviewed only once. The failure review is told the user's messages to the worker.

### Reviews when the worker goes in circles
When the worker calls the same tool with the same arguments 3 times in a row, or goes back
and forth between the same two calls for 3 rounds (or the live proxy sees the same text
again), the failure reviewer looks at the task, the latest steps and the
changes so far (DeepSeek by default, `ORCH_FAIL_REVIEWER`), and sends a concrete way forward into the running attempt. It gets the result
of the newest run of the test outside the sandbox as the orchestrator saw it – passed,
failed, still running or not run, and whether the files changed since – and the fixed tip
says the same, so neither calls a test passed when it failed. Before the
answer arrives, the worker gets a fixed tip at once. An answer that goes round in circles in
itself is cut off by the live proxy and asked again with the tip in the same answer to the
worker (at most twice per model call, and not while a tool call is under way); the retry
waits up to a minute for the review's tip, otherwise the fixed tip is used. The next attempt
at the task is told what the worker went round in circles on. At most `ORCH_LOOP_REVIEWS`
(2) per attempt; the model test never gets this help.

### Worker score
After each milestone the worker models that worked in it get a short review and a 1–10 score,
saved on the milestone in `plan.json` and shown in the Plan tab, in the question when the
milestone is done, and in the worker list under ⚙. The judge gets the counted
facts, the worker's whole summary, the output of failed tests and the milestone review's
important findings, and is told when nobody reviewed the work: then missing findings mean
nothing, and 9 or 10 is only given for reviewed work. Claude judges by default and uses a little of your Claude subscription;
another model can be chosen with `ORCH_WORKER_SCORE` as `provider` or `provider:model` (e.g.
`claude:opus`, `deepseek:model`, `nvidia:model`, `local:model`), and with
`ORCH_WORKER_SCORE=deepseek`, or when Claude can't answer, DeepSeek judges. A chosen local
model is the only judge. If no judge
gives a usable answer, the score is calculated from the facts: tasks, attempts, failed
tests, repeated tool calls and tool errors. A project that keeps everything local sends
nothing to the cloud and gets the calculated score, unless a local judge is chosen. `ORCH_WORKER_SCORE=0` turns it off.

While the project runs, scores given from outside in `.orch/logs/worker_scores.json` – a list
of `{"title", "score"}` – are saved on the done milestones that have no score yet, and the
file is removed afterwards.

The model's average across all projects is shown in the worker lists (⭐ average and number of
milestones). The **⭐ Reviews** tab lists every review across all projects, newest first; tap a
model to see only its reviews, and filter by project or by scores under 6. Scores are on three scales – from a judge with a review, from a judge without
one, and calculated – and only the best kind a model has counts; a score without a review is
marked *· ingen review af arbejdet* (no review of the work). Under ⚙ the card **modeller i
praksis** (models in practice) shows each model's ⭐ score and a foldable list of the score and
review per milestone.

### Learned rules

The best source is the test review; in reverse engineering projects the report review counts the same way. When it keeps sending the model's tasks back for the
same kind of fault – at least three tasks from two milestones, across your projects – a
judge sorts the findings into general kinds of fault and suggests a short rule against the
most common kind. A rule against faults in reports starts with "I rapporter:". A rule may sharpen one of the worker's fixed rules (quoted word for word),
but never loosen one; a rule that names a file, an identifier, a milestone or a project's own
term, or uses an example from a project, is refused. A rule can be limited to reverse
engineering or firmware tasks. A task also counts as sent back when the worker got the findings while
still on the task and fixed them. Otherwise, when the same kind of weakness shows up in the
worker model's review in at least two milestones, a judge may suggest a short rule against
it. The judge is Claude or DeepSeek, as for the worker score. If no judge can answer, the
question is asked again after the next milestone.

The suggestion waits under **🎓 Lærte regler** on the
Orchestrator tab; a badge on the tab and the question when a milestone is done (and its push
message) say how many wait. You approve it with **✔ Brug**, edit it, or reject it with
**✕ Afvis**; a rejected rule is not suggested again, and you can still choose **↩ Brug
alligevel**. An approved rule is added to the worker's prompt from the next attempt, for that
model in every project. A rule from the test reviews shows how many tasks were sent back
before and after it was approved (a task under way then counts on neither side); the other
kind shows the model's average score before and after, comparing only milestones of the same
kind (with or without a review). The
context size in a local model's name does not matter (`qwen4-35b-64k` and `qwen4-35b-128k`
share rules), and neither does where it runs (Ollama, Strata or cloud); a model never gets
another model's rules. The button **Kun reverse eng.** limits a rule to reverse engineering or
firmware tasks, and **Til alle opgaver** makes it apply to all tasks again. At most 8 approved
rules per model and 3 waiting. It requires the test review or the worker score; `ORCH_WORKER_LESSONS=0` (or ⚙ → Kontrol) turns
suggestions off and stops using the rules in this project. The model test never uses them.

The rules are kept in `worker-lessons.json` in the orchestrator folder (not in git).

## Cost

Rough numbers with `deepseek-flash`:

| What | Typical cost |
|---|---|
| Planning call | under a cent |
| Review | about a cent |
| Report review (reverse engineering) | 1–3 cents |
| Failed-test review | about half a cent |
| Cloud task | a few cents |
| A whole milestone, everything in the cloud | $0.20 – $1 |

After every cloud call the orchestrator prints tokens and an estimated price (with DeepSeek
from its price page, including cheaper off-peak hours). For NVIDIA the log says *gratis*
(free), for OpenCode Go *på Go-abonnementet* (on the Go subscription; its calls count against
the 5-hour, weekly and monthly limits), and for Gemini or another provider *pris ukendt*
(price unknown), and the running total
in the log is DeepSeek's alone (see the API's own usage page; with a Gemini key in a project
with billing, Google charges for the calls and only its usage page knows), and
`ORCH_CLOUD_PRICES` does not apply. Override or add DeepSeek prices with
`ORCH_CLOUD_PRICES`, a JSON object like `{"flash": [cache hit, cache miss, output]}` in
USD per 1M tokens; the model name is matched by substring, with `flash` and `pro` as
fallbacks. Everything is logged in
`.orch\logs\cloud-usage.jsonl`; the web view's ⚙ tab shows spend per day, month, milestone,
task and project (all registered projects) and, with DeepSeek, the account balance.

Transient DeepSeek errors (429, 5xx, network) are retried with exponential backoff, at most
`ORCH_DEEPSEEK_RETRIES` (4) times; a bad key (401) or a bad request (400) fails at once.

## Daily budget

Under **⚙** or on the Orchestrator tab you can set **Dagsbudget for DeepSeek ($)** (daily budget). When today's spend
reaches it, the rest of the day runs locally: no ☁ tasks, no escalation, no reviews and no
info panel explanation from a DeepSeek planner. With
Claude Code as the worker, only the reviews stop for the rest of the day; Claude keeps
working. In cloud-only mode the run stops instead ("run it again tomorrow, or raise the
budget"). You get one push per day when the budget is hit. Leave it empty for no limit. The
budget counts cloud spend from every registered project, also those in other folders.
