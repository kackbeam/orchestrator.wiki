[Dansk](Installation-da)

# Installation

## Requirements

| Needed | Notes |
|---|---|
| **Windows 10/11** | Developed and tested on Windows with PowerShell. Most of the code is plain Python, but paths and helper scripts assume Windows. |
| **Python 3.12+** | Standard library only – nothing to `pip install` for the orchestrator itself. `--planner claude` (and the Claude analysis) need the `anthropic` package: `pip install anthropic`. |
| **Git** on PATH | Each project must be a git repo (or becomes one on `init`). |
| **A worker** | DeepSeek Harness (`dsh`) with a `headless` profile (default), Hermes Agent (`hermes -z`), or Claude Code (`claude`, Opus or Haiku). |
| **A planner** | DeepSeek API (default), NVIDIA NIM, Google Gemini, Claude, or a local model in Ollama. |

Optional:
- [Ollama](https://ollama.com) – local worker models and the vision model (Qwen4 35B) used by the [image tool](Sandbox-Test-Bridge-and-Image-Tool).
- `opencv-python-headless` – so the [image tool](Sandbox-Test-Bridge-and-Image-Tool) can read video as single frames.
- [Strata](https://github.com/Niko1221/Strata) – a faster local worker (see [Strata as local worker](#strata-as-local-worker)).
- [ntfy](https://ntfy.sh) – [push notifications](Push-Notifications) on your phone.
- [Tailscale](https://tailscale.com) – [reach the web view](Remote-Access-with-Tailscale) away from home.
- [GitHub CLI](https://cli.github.com) (`gh`, signed in with `gh auth login`) – to add a project from one of your own GitHub repositories from the web view.
- Node.js – for `kontekst.mjs` (context usage of the newest dsh session).

## 1. Get the code

```powershell
git clone https://github.com/kackbeam/orchestrator.git
cd orchestrator
```

## 2. Choose a planner

The planner knows the whole goal, plans one milestone at a time and writes the documentation.
It never edits code.

| Planner | Flag | Needs | Notes |
|---|---|---|---|
| DeepSeek | `--planner deepseek` (default) | `DEEPSEEK_API_KEY` | Uses `deepseek-flash`; a planning call usually costs under a cent. Change model with `ORCH_DEEPSEEK_MODEL`. |
| NVIDIA NIM | `--planner nvidia` | `NVIDIA_API_KEY` | Uses Nemotron 3.5 Super 120B by default; change model with `ORCH_NVIDIA_PLANNER_MODEL`. Reviews still use DeepSeek. A planner call gives up after 5 minutes, since NVIDIA's free endpoints can hang. |
| Google Gemini | `--planner gemini` | `GEMINI_API_KEY` | Uses Gemini 3.8 Flash by default; change model with `ORCH_GEMINI_PLANNER_MODEL`. It has a free quota with limits per minute and per day: at the minute limit the call waits as long as Google asks, and at the daily limit it fails. Reviews still use DeepSeek. |
| Claude | `--planner claude` | Claude Code CLI signed in (subscription), or `ANTHROPIC_API_KEY` with credit as fallback | Tries the Claude Code CLI first (on your subscription – it never sees `ANTHROPIC_API_KEY`); if that fails, it uses the API key. You can pick its model (`ORCH_CLAUDE_MODEL`) in the planner pill at the top or under ⚙: Opus, Sonnet or Haiku, or leave it at Claude Code's own default. API calls show their cost after each call. |
| OpenCode Go | `--planner opencode` | `OPENCODE_GO_API_KEY` | Uses `deepseek-v4.1-flash` by default; change model with `ORCH_OPENCODE_PLANNER_MODEL`. A subscription with limits per 5 hours, week and month; when the limit is reached, DeepSeek plans instead. Reviews still use DeepSeek. |
| Local | `--planner local` | Ollama | Free, but weaker at splitting hard work. Model: `ORCH_LOCAL_MODEL`. |

```powershell
setx DEEPSEEK_API_KEY "your-key"

# Optional: NVIDIA NIM as the cloud worker instead of DeepSeek
# setx ORCH_CLOUD_PROVIDER nvidia
# setx NVIDIA_API_KEY "your-key"

# Optional: Google Gemini instead
# setx ORCH_CLOUD_PROVIDER gemini
# setx GEMINI_API_KEY "your-key"

# Optional: OpenCode Go instead
# setx ORCH_CLOUD_PROVIDER opencode
# setx OPENCODE_GO_API_KEY "your-key"
```

Open a new terminal afterwards so the variable is visible.

The cloud worker can run on NVIDIA NIM instead of DeepSeek (`ORCH_CLOUD_PROVIDER=nvidia`,
key in `NVIDIA_API_KEY`), on Google Gemini (`ORCH_CLOUD_PROVIDER=gemini`, key in
`GEMINI_API_KEY`) or on OpenCode Go (`ORCH_CLOUD_PROVIDER=opencode`, key in
`OPENCODE_GO_API_KEY`); the milestone and failure reviews stay on DeepSeek, and the planner can
also run on NVIDIA NIM (`--planner nvidia`), Gemini (`--planner gemini`) or OpenCode Go
(`--planner opencode`). See
[Cloud Worker and Reviews](Cloud-Worker-and-Reviews#cloud-provider).

> The DeepSeek *account login* used by the dsh app does not work in headless mode. Make a
> separate API key on platform.deepseek.com for `DEEPSEEK_API_KEY`.

## 3. Set up a worker

### DeepSeek Harness (default)

The orchestrator runs:

```
dsh --profile headless --permission-mode workspace-write --approval-policy never -
```

with the task prompt on stdin – a fresh session for every task. Give the `headless` profile
(`%USERPROFILE%\.dsh\profiles\headless\cordis.patch.yml`) your Ollama models and a default
model with a large context (the author uses a 256k-context Qwen model). If compaction for
thinking models fails with "no text summary content", raise its `maxTokens` (16384 works).

If `dsh` isn't in the default place, set `DSH_CMD` to its path.

### Hermes Agent

```powershell
python orchestrator.py run <project> --worker hermes
```

The orchestrator always gives Hermes a model (Qwen4 35B · 64k by default; `ORCH_HERMES_MODEL`
changes it) and the name of the Ollama provider from Hermes' `config.yaml`, so Hermes does
not use its own default, which can be in the cloud. If `config.yaml` has no local Ollama
provider, Hermes picks the provider itself and the run warns; `ORCH_HERMES_PROVIDER` names
one. In `-z` mode
Hermes approves all commands itself, and there is no live view (token use is shown when the
task ends).

### Claude Code as worker

If `claude` (Claude Code) is installed, you can choose it as the worker for every task: pick
**🟠 Claude · Opus** or **🟠 Claude · Haiku** in the worker pill, set it under ⚙, or use
`--worker claude` (model with `ORCH_CLAUDE_WORKER_MODEL`, default `opus`). It runs on your
Claude subscription, with no API cost. With the dsh worker, Claude Code can also take over
after repeated failures (default after 3, chosen under ⚙ or with
`ORCH_CLAUDE_ESCALATE_AFTER`). See
[How It Works](How-It-Works#claude-code-as-the-worker-for-every-task).

### Strata as local worker

[Strata](https://github.com/Niko1221/Strata) is a separate model server that runs Qwen4 35B about twice as fast as Ollama on a 16 GB graphics card. Install Strata and let it download the model once (about 37 GB):

```powershell
strata launch --family qwen4-35b-a3b --model balanced --context 128k --vision off --port 8090 --set STRATA_Q4S_PCIE_TIER=0
```

With the dsh worker, **Strata Qwen4 35B · 128k** is then in the list of local models under ⚙ (as worker and planner) and in the model test. The orchestrator starts Strata when a task needs it and frees Ollama's models first, because the card has no room for both. Strata lets go of the card after 10 minutes without use, or as soon as a model in Ollama is needed. While the worker runs on Strata, local test reviews and tips from a local planner are answered by Strata too. Strata can also be the planner: it then runs with the model's own context (128k), and if the worker has another Strata model on the graphics card, that model answers instead and the log says so. The graphics card holds only one Strata model, so in the planner list a model the worker is using is shown greyed out with the reason, and choosing a Strata worker model other than the planner's switches the planner too.

**Strata Glimmer 1.5 Abliterated · 128k** is a second model you can add: Muse Glimmer 1.5 30B with the refusals removed. Fetch the model and its helper model (14.3 GB) and let Strata install them with the engine they need (556 MB); the commands are in the [README](https://github.com/kackbeam/orchestrator/blob/main/README.md#strata-as-local-worker). Strata calls it the same as the plain Glimmer, so it appears in the list only when Strata's setup points at its own file. Strata has one model at a time: when the worker needs the other one, the orchestrator starts Strata again with it (about a minute), but not while Strata is answering another worker; the switch says Strata is in use with that model.

## 4. Optional extras

```powershell
# The shared web page starts by itself when you log in to Windows, and again within a minute if it closes
.\autostart.ps1

# Push notifications
python orchestrator.py notify
```

See [Web View](Web-View), [Push Notifications](Push-Notifications) and
[Remote Access with Tailscale](Remote-Access-with-Tailscale).

## Next

→ [Getting Started](Getting-Started)
