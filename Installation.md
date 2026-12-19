# Installation

## Requirements

| Needed | Notes |
|---|---|
| **Windows 10/11** | Developed and tested on Windows with PowerShell. Most of the code is plain Python, but paths and helper scripts assume Windows. |
| **Python 3.12+** | Standard library only – nothing to `pip install` for the orchestrator itself. `--planner claude` (and the Claude analysis) need the `anthropic` package: `pip install anthropic`. |
| **Git** on PATH | Each project must be a git repo (or becomes one on `init`). |
| **A worker** | DeepSeek Harness (`dsh`) with a `headless` profile (default), or Hermes Agent (`hermes -z`). |
| **A planner** | DeepSeek API (default), Claude, or a local model in Ollama. |

Optional:
- [Ollama](https://ollama.com) – local worker models and the small vision model used by the [image tool](Sandbox-Test-Bridge-and-Image-Tool).
- [ntfy](https://ntfy.sh) – [push notifications](Push-Notifications) on your phone.
- [Tailscale](https://tailscale.com) – [reach the web view](Remote-Access-with-Tailscale) away from home.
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
| NVIDIA NIM | `--planner deepseek` + `ORCH_CLOUD_PROVIDER=nvidia` | `NVIDIA_API_KEY` | The same OpenAI-compatible API through another provider; model `qwen/qwen4-35b-a3b`, change with `ORCH_CLOUD_MODEL`. See [Cloud Worker and Reviews](Cloud-Worker-and-Reviews#cloud-provider). |
| Claude | `--planner claude` | `ANTHROPIC_API_KEY` with credit | Cost is shown after each call. |
| Local | `--planner local` | Ollama | Free, but weaker at splitting hard work. Model: `ORCH_LOCAL_MODEL`. |

```powershell
setx DEEPSEEK_API_KEY "your-key"

# Optional: NVIDIA NIM instead of DeepSeek
# setx ORCH_CLOUD_PROVIDER nvidia
# setx NVIDIA_API_KEY "your-key"
```

Open a new terminal afterwards so the variable is visible.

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

Hermes uses its own configuration; `ORCH_HERMES_MODEL` overrides the model. In `-z` mode
Hermes approves all commands itself, and there is no live view (token use is shown when the
task ends).

## 4. Optional extras

```powershell
# The shared web page starts by itself when you log in to Windows
.\autostart.ps1

# Push notifications
python orchestrator.py notify
```

See [Web View](Web-View), [Push Notifications](Push-Notifications) and
[Remote Access with Tailscale](Remote-Access-with-Tailscale).

## Next

→ [Getting Started](Getting-Started)
