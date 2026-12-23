[Dansk](Troubleshooting-da)

# Troubleshooting

## The worker

**The worker never gets going / every attempt ends with a server error.**
Infrastructure errors (e.g. "SERVER: 502", "Ollama ikke tilgængelig" – Ollama not available –
or "Strata ikke tilgængelig") don't count as attempts. If Ollama is down, the orchestrator
waits and retries (3 times per task) and pushes once. Check that Ollama runs and the model is
pulled. If the worker runs on Strata and Strata doesn't answer, the orchestrator starts Strata
again and waits the same way.

**dsh gives up on long steps and restarts them.**
Writing a big file means minutes of silence from Ollama. The live proxy raises dsh's limits to
60 minutes; if you turned it off with `ORCH_NO_LIVE=1`, the old 5/10-minute limits apply.
See [Live View](Live-View-and-Monitoring#how-it-works-the-live-proxy).

**Compaction fails with "no text summary content".**
The thinking model used the whole compaction budget for thinking. Raise compaction
`maxTokens` in the dsh profile (16384 works).

**Two things on the same local model are slow.**
Ollama queues calls, so a dsh chat on the same model as the worker makes both wait. Don't
run them at the same time.

**"ACCOUNT_SIGN_IN_REQUIRED" with DeepSeek.**
The DeepSeek account login doesn't work in dsh headless mode. Use an API key in
`DEEPSEEK_API_KEY`.

**Browser or emulator tests fail inside the worker.**
They can't start in the sandbox. The worker should use the
[test bridge](Sandbox-Test-Bridge-and-Image-Tool).

**`tempfile.mkdtemp` folders can't be opened.**
Use a folder under `.tmp\` made with `os.makedirs`.

## The orchestrator

**I changed `orchestrator.py` – do I need to restart?**
No. Between tasks the running orchestrator restarts itself on new code (if it compiles).
See [How It Works](How-It-Works#new-code-without-a-restart).

**The cheat guard stops on something harmless.**
E.g. the word `fake` for deliberately wrong test data. A judge (the planner, or Claude when the
planner is local) may settle the case by itself; if the guard still asks you, answer `c` to
commit anyway, or `a` for an analysis if no judge has analysed it yet. Turn it off under
⚙ → Kontrol (`ORCH_GUARD_AUTO=0`). See [Safety and the Cheat Guard](Safety-and-the-Cheat-Guard).

**I want to stop cleanly.** `python orchestrator.py pause <project>` or ⏸ on the web page.

## The web view

**"Ingen adgang" (no access).** The browser didn't send the key. Reload; if that doesn't
help, open the `?k=…` link once more (key in `web-token.txt`).

**The page looks old.** Pages reload themselves when `webview.py` changes – but a page opened
before that feature existed must be reloaded by hand once.

**Can't reach it from the phone.** See
[Remote Access with Tailscale](Remote-Access-with-Tailscale#when-it-doesnt-work). With
another VPN on the phone (e.g. Mullvad), use Tailscale Funnel.

**Two servers answer on port 8765.** Check with `netstat -ano | findstr :8765` and stop the
extra one (`python orchestrator.py web --stop` stops the shared page).

## Notifications

**No pushes arrive.** See [Push Notifications](Push-Notifications#no-notifications-arrive).
Also check quiet hours and event switches under ⚙ → 🔔.
