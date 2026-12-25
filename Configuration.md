[Dansk](Configuration-da)

# Configuration

Settings come from three places, strongest first:

1. **The web page** – ⚙ in the [web view](Web-View#settings), saved per project in
   `.orch/settings.json`. Applied between tasks; the orchestrator restarts itself to use them.
2. **`run` flags** – `--planner`, `--worker`, `--no-cloud`, `--cloud-only`.
3. **Environment variables** – below. Set them with `setx NAME value` (new terminal afterwards)
   or for one session with `$env:NAME = "value"`.

## Keys

| Variable | Meaning |
|---|---|
| `DEEPSEEK_API_KEY` | DeepSeek: planner, reviews, and the cloud worker when its provider is DeepSeek |
| `NVIDIA_API_KEY` | NVIDIA NIM: the cloud worker with `ORCH_CLOUD_PROVIDER=nvidia`, and `--planner nvidia` |
| `GEMINI_API_KEY` | Google Gemini: the cloud worker with `ORCH_CLOUD_PROVIDER=gemini`, the test review with `ORCH_TEST_REVIEWER=gemini`, and `--planner gemini` |
| `OPENCODE_GO_API_KEY` | OpenCode Go: the cloud worker with `ORCH_CLOUD_PROVIDER=opencode`, the test review with `ORCH_TEST_REVIEWER=opencode`, and `--planner opencode` |
| `ANTHROPIC_API_KEY` | Fallback for `--planner claude` and Claude analysis (if Claude Code isn't signed in). It is not passed to the Claude Code CLI, which always runs on your subscription |

## Planner

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_DEEPSEEK_MODEL` | `deepseek-flash` | The planner's model |
| `ORCH_NVIDIA_PLANNER_MODEL` | `nvidia/nemotron-3.5-super-vl-120b-a12b` | The planner's model with `--planner nvidia` |
| `ORCH_GEMINI_PLANNER_MODEL` | `gemini-3.8-flash` | The planner's model with `--planner gemini` |
| `ORCH_OPENCODE_PLANNER_MODEL` | `deepseek-v4.1-flash` | The planner's model with `--planner opencode` |
| `ORCH_CLAUDE_MODEL` | Claude Code's default | The planner's model with `--planner claude`, the model for the Claude analysis and for the Claude Code worker on escalation: `opus`, `sonnet` or `haiku`, sent to the Claude Code CLI as `--model`. Empty = Claude Code's own default |
| `ORCH_DEEPSEEK_MAX_TOKENS` | 131072 | Max output tokens per planner call |
| `ORCH_DEEPSEEK_RETRIES` | 4 | Retries on transient DeepSeek errors (429/5xx/network), with exponential backoff; 400/401 fail at once |
| `ORCH_LOCAL_MODEL` | `qwen4-35b-64k:latest` | Model for `--planner local` |
| `ORCH_PLANNER_EFFORT` | | How much the planner thinks when it plans a milestone: `off`, `low`, `medium`, `high`, `max` (⚙ → Planlægger-tænkning). Works with DeepSeek, Claude, NVIDIA, Gemini, OpenCode Go and local models. A model without the level gets the nearest one, and if the provider refuses it, the model's own default is used. Empty = the model's own default |

## Worker

| Variable | Default | Meaning |
|---|---|---|
| `DSH_CMD` | dsh in DeepSeek Harness | Path to `dsh` |
| `ORCH_DSH_MODEL` | headless profile's default | Local model for the dsh worker |
| `ORCH_STRATA_PORT` | `8090` | The port Strata answers on |
| `ORCH_HERMES_MODEL` | `qwen4-35b-64k:latest` | Model for `--worker hermes` |
| `ORCH_HERMES_PROVIDER` | the Ollama provider in Hermes' `config.yaml` | Provider for `--worker hermes`. The orchestrator looks in Hermes' `config.yaml` for a provider that points at Ollama on the local machine; without one Hermes chooses itself, which can be in the cloud, and the run warns |
| `ORCH_WORKER_EFFORT` | | How much the worker thinks: `off`, `low`, `medium`, `high`, `max` (⚙ → Worker-tænkning). Works with local models (Ollama, Strata, Hermes), Claude Code and the cloud models. A model without the level uses its nearest one, and if the server refuses it, the worker asks again without it. A lower level does not apply to hard tasks handed on to the cloud or Claude. Empty = the model's own default. The old name `ORCH_CLOUD_EFFORT` still works |
| `ORCH_WORKER_TIMEOUT_MIN` | 150 (dsh) / 90 (hermes) | Max minutes per worker attempt. A dsh worker that is writing when the time is up gets a third more, at least 10 minutes, once per attempt |
| `ORCH_CLAUDE_ESCALATE_AFTER` | 3 | After this many failed attempts at one task (dsh worker), the next attempt runs on Claude Code (`claude -p`, subscription) if `claude` is installed. `0` = never |
| `ORCH_CLAUDE_WORKER_MODEL` | `opus` | The Claude Code model when Claude is the worker for every task (`--worker claude`): `opus` or `haiku` |
| `ORCH_LOOP_ABORT` | 8 | Stops the worker when it calls the same tool with the same arguments this many times in a row, or goes back and forth between the same two calls for that many rounds; the attempt counts as failed. A tip from the guard first gets a few calls to work; twice the limit always stops, and repeated waiting on a background job (`job_output`, `wait_agent`) stops only at five times the limit, and only when the same wait has also lasted at least 30 minutes. `0` = never |
| `ORCH_WORKER_EXTRA_RULES` | | Your own extra rules, added at the end of every worker prompt from the next attempt (also set on the Orchestrator tab) |
| `ORCH_SCOUT` | on | `0` turns it off; the orchestrator then does not send out a helper of its own before a big task. It has a switch under ⚙ and on the Crew tab (only with the dsh worker) |
| `ORCH_SCOUT_MIN_KB` | 50 | How many KB of text the task's files must hold before that helper is sent out |
| `ORCH_SUBAGENTS` | on | `0` turns the worker's own subagents off: it then gets no subagent tools and no rule about them. It has a switch under ⚙ and on the Crew tab (only with the dsh worker). The scout has its own switch |
| `ORCH_CRAFT_ANYTHING` | 0 | `1` gives the worker Craft Anything's reading tools for programs (dsh and Claude, not Hermes; only files in the project folder; requires Craft Anything installed). On in new reverse engineering projects, not for Amiga programs |
| `ORCH_WORKER_CONTEXT_K` | the worker model's own: a chosen model its own, otherwise 256 (dsh) / 64 (hermes) | Worker context in k tokens, as told in the prompts |
| `ORCH_DSH_MODEL_TIMEOUT_MIN` | 60 | Max minutes per model call from dsh to the local model server (Ollama or Strata, via the live proxy) |
| `ORCH_NO_LIVE` | | `1` turns the live proxy off (except for OpenCode Go, which needs it for its headers) |
| `ORCH_CONTEXT_MAX` | from Ollama | Context window size shown in the live view |
| `ORCH_SNAPSHOT` | 1 | `0` turns off the git snapshot of the working tree before each worker attempt (`refs/orch/<task>/<attempt>`); HEAD is not touched |
| `ORCH_TEST_RECHECK` | `auto` | Re-run passing tests: `auto` (after an earlier failure), `always`, `never` |
| `ORCH_TEST_ALLOW` | | Comma-separated programs a test may start, e.g. `python,node`; tests that start anything else are refused, also via the test bridge. Empty = all allowed |

## Test run

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_TEST_TIMEOUT_MIN` | 30 | Max minutes for one run of a task's test |
| `ORCH_POWERSHELL` | `powershell` | PowerShell program used to run tests |
| `ORCH_RED_TEST` | | `1`: when a task adds or changes test files, run the test on the state before the task's changes; if it already passes there, the task goes back to the worker once |
| `ORCH_TEST_REUSE` | 1 | `0` turns off reuse of the worker's last passing bridge run as the final test (only used when nothing in the project changed since) |
| `ORCH_TEST_KEYS` | | Names of API keys the project's tests may have anyway, separated by commas |

## Cloud

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_CLOUD_PROVIDER` | `deepseek` | The cloud worker's API: `deepseek`, `nvidia` (NVIDIA NIM), `gemini` (Google Gemini) or `opencode` (OpenCode Go). The planner is chosen separately, and milestone and failure reviews use DeepSeek by default, the worker score uses Claude and the guard uses the planner, while each can be given its own model; the test review can use Claude, NVIDIA, Gemini or a local model |
| `ORCH_NO_FALLBACK` | | `1`: no automatic switch from NVIDIA, Gemini or OpenCode Go to DeepSeek when they are down, Gemini's daily quota is used up or the Go limit is reached, no OpenCode Go planner fallback to DeepSeek, and a task stays on a cloud model that is too slow |
| `ORCH_SLOW_WAIT_S` | 60 | A cloud model that waits at least this many seconds before its first output, four calls in a row, is too slow: the task moves to another model, and the attempt does not count. This can also be local Strata with cloud only. `0` = never |
| `ORCH_STALL_S` | 300 | A cloud call that has given nothing new for this many seconds is stopped and asked again by the live proxy; twice in a row, the task moves to another model. `0` = never |
| `ORCH_CLOUD_BASE_URL` | by provider | The cloud API's base URL, no trailing `/` |
| `ORCH_CLOUD_API_KEY` | | The key directly, instead of the environment variable |
| `ORCH_CLOUD_API_KEY_ENV` | by provider | Name of the variable holding the cloud key (`DEEPSEEK_API_KEY` / `NVIDIA_API_KEY` / `GEMINI_API_KEY` / `OPENCODE_GO_API_KEY`) |
| `ORCH_CLOUD_ONLY` | | `1`: every task in the cloud |
| `ORCH_CLOUD_MODEL` | `deepseek-flash` (DeepSeek) / `nvidia/nemotron-3.5-super-vl-120b-a12b` (NVIDIA) / `gemini-3.8-flash` (Gemini) / `deepseek-v4.1-flash` (OpenCode Go) | Cloud worker model |
| `ORCH_CLOUD_MAX_TOKENS` | 131072 (DeepSeek) / 65536 | Max output tokens per cloud call. The cloud worker gets at most 65536, so dsh keeps more of the context for the task; setting the variable yourself applies to the worker too |
| `ORCH_CLOUD_MAX` | 4 | ☁ tasks per milestone |
| `ORCH_CLOUD_CONTEXT_K` | 256 | Context dsh plans for |
| `ORCH_CLOUD_PRICES` | DeepSeek's prices | Override or add prices as JSON: `{"flash": [cache hit, cache miss, output], ...}` in USD per 1M tokens; the model name is matched by substring, `flash` and `pro` are the fallbacks. DeepSeek's built-in prices apply only to DeepSeek; the log shows *gratis* (free) for NVIDIA, *på Go-abonnementet* (on the Go subscription) for OpenCode Go and *pris ukendt* (price unknown) for other providers |
| `ORCH_CLOUD_POOL` | | Cloud model pool as JSON: a list of `{"provider", "model"}` with provider `deepseek`, `nvidia`, `gemini` or `opencode` (also set on the Orchestrator tab; at most 20 models). Empty = the selected cloud model |
| `ORCH_POOL_DOWN_MIN` | 30 | Minutes the pool skips a cloud model that failed |
| `ORCH_POOL_MIN_TPS` | 8 | Cloud models measured slower than this (tokens/s) are used last by the pool |

## Reviews

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_REVIEW_TESTS` | 1 | `0` turns test review off |
| `ORCH_REVIEW_REPORTS` | 0 | `1` reviews the analysis reports in reverse engineering projects against the code (on in new reverse engineering projects that may use the cloud) |
| `ORCH_TEST_REVIEWER` | `deepseek` | Who reviews the tests and reports: `deepseek`, `claude`, `nvidia`, `gemini`, `opencode` or `local` (Claude uses your subscription and falls back to DeepSeek when it does not answer; a local model also works with `--no-cloud`) |
| `ORCH_TEST_REVIEW_DEEPSEEK_MODEL` | | The DeepSeek model when DeepSeek reviews the tests; empty = the same as the planner's DeepSeek model |
| `ORCH_TEST_REVIEW_NVIDIA_MODEL` | `nvidia/nemotron-3.5-super-vl-120b-a12b` | The model when NVIDIA reviews the tests |
| `ORCH_TEST_REVIEW_GEMINI_MODEL` | `gemini-3.8-flash` | The model when Gemini reviews the tests |
| `ORCH_TEST_REVIEW_OPENCODE_MODEL` | `deepseek-v4.1-flash` | The model when OpenCode Go reviews the tests |
| `ORCH_TEST_REVIEW_LOCAL_MODEL` | `qwen4-35b-64k:latest` | The Ollama model when a local model reviews the tests |
| `ORCH_TEST_REVIEW_CLAUDE_MODEL` | `sonnet` | The Claude model when Claude reviews the tests: `opus`, `sonnet` or `haiku` |
| `ORCH_REVIEW_MILESTONE` | 1 | `0` turns milestone review off |
| `ORCH_MILESTONE_REVIEWER` | | Who reviews a finished milestone: `provider` or `provider:model` (e.g. `claude:opus`, `gemini:model`, `local:model`). Empty = DeepSeek. A chosen cloud model is not used with `--no-cloud`; a local model works there |
| `ORCH_FAIL_REVIEWER` | | Who reviews a failed test and a worker going in circles: `provider`, `provider:model` or `off`. Empty = DeepSeek. Not a local model; a chosen cloud model is not used with `--no-cloud` |
| `ORCH_FAIL_REVIEWS` | 3 | Reviews of failed tests per attempt |
| `ORCH_LOOP_REVIEWS` | 2 | Reviews when the worker goes in circles, per attempt |
| `ORCH_WORKER_SCORE` | `claude` | Who grades the worker model after each milestone: `claude`, `deepseek`, `0` (off), or `provider` / `provider:model` (e.g. `claude:opus`, `local:qwen4-35b-64k`). Without a usable answer from the judge, the score is calculated from the counted facts. With `--no-cloud` only a local model or Claude is used |
| `ORCH_WORKER_LESSONS` | | `0` turns learned rules off: no suggestions, and approved rules are not added to the worker's prompt in this project |

## Cheat guard

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_GUARD_AUTO` | on | `0` turns off the cheat guard settling clear cases itself; it then asks you every time |
| `ORCH_GUARD_JUDGE` | | Who judges a flagged change: `provider` or `provider:model`. Empty = the planner (Claude when the planner is local). A local model only gives a recommendation, and with `--no-cloud` only a local model or Claude is used |

## Test bridge and image tool

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_BRIDGE_MAX_RUNS` | 20 | Test runs outside the sandbox per attempt |
| `ORCH_BRIDGE_WAIT_S` | 540 | Seconds the helper waits for a bridge run |
| `ORCH_VISION_MODEL` | the choice on the Orchestrator tab | Vision model for the image tool. Empty = the model chosen under **👁 Billeder og video** (Qwen4 35B by default; Qwen 2.5 VL 7B is the small one) |
| `ORCH_VISION_MAX` | 15 | Files per attempt (images or videos) |
| `ORCH_VIDEO_FRAMES` | 8 | Frames a video is sent as |

## Web view and notifications

| Variable | Default | Meaning |
|---|---|---|
| `ORCH_WEB` | 1 | `0` turns the web view off |
| `ORCH_WEB_PORT` | 8765 | Port |
| `ORCH_WEB_HOST` | `0.0.0.0` | `127.0.0.1` hides the page from the home network |
| `ORCH_WEB_URL` | detected | Address put in push messages (normally found from Tailscale) |
| `ORCH_NTFY` | | ntfy topic or address, instead of `notify.txt` |
| `ORCH_NOTIFY_HOURS` | 3 | Push when a task has run this long without passing |

## Files in the orchestrator folder (not in git)

| File | Contents |
|---|---|
| `web-token.txt` | The web view's secret key |
| `web-service.log` | Output from the shared web page (it runs without a window) |
| `notify.txt` | The ntfy topic |
| `projects.json` | Projects shown in the project picker |
| `model-mem.json` | Measured model memory use (for the GPU-fit estimate) |
| `report.json` | Morning report on/off and time |
| `worker-lessons.json` | Learned rules per worker model: approved, waiting and rejected, shared by all projects |
| `vision-model.txt` | The vision model chosen on the Orchestrator tab, shared by all projects |
| `crew.json` | Each character's own numbers across all projects: how many times it has been at work, solved and failed tasks, files opened, searches, tokens, badges and the latest task (only for fun) |
| `bench\` | [Model test](Model-Test) and speed test results, status, logs and temporary projects |
| `reverse-job.json` | The latest [reverse engineering](Reverse-Engineering) job for the web view |
| `re-tools\` | Downloaded tools for [reverse engineering](Reverse-Engineering) |
| `re-uploads\` | Programs sent from another device to [reverse engineering](Reverse-Engineering), until the project has its own copy; leftovers more than a day old are cleared the next time you send a file |
