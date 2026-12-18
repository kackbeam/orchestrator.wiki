# Push Notifications

The orchestrator can buzz your phone via [ntfy](https://ntfy.sh) when it needs you.

## Setup

1. Run `python orchestrator.py notify`. It creates `notify.txt` with a random topic.
2. Install the **ntfy** app on the phone, tap **+** and subscribe to the topic.
3. Run `python orchestrator.py notify` again: a test message arrives.

Instead of the file you can set `ORCH_NTFY` to a topic or a full address of your own ntfy
server. Delete `notify.txt` to turn notifications off.

**The topic is a secret:** anyone who knows its name can read the messages. That's why they
only contain the project folder's name, the task id and a short reason – never code or test
output.

## What pushes

| Event | Default |
|---|---|
| A question waits for you (milestone approval, suspicious change, stuck task …) | on |
| Errors (crash, Ollama down, worker failure) | on |
| A milestone or the whole run is done | on |
| A task has run longer than `ORCH_NOTIFY_HOURS` (3) without passing | on |
| The model seems to go in circles | on |

If the [web view](Web-View) is reachable via Tailscale, tapping a notification opens it.

## Push settings on the web page

Under **⚙ → 🔔 Push-beskeder** you can switch each event type on or off and set **quiet
hours** (e.g. 22:00–07:00). During quiet hours non-urgent messages are held back and
delivered afterwards as one summary ("🌙 Mens det var stille (n)" – while it was quiet).
You can let urgent ones through or hold everything. The card also has a test button and
shows the last pushes with their status (sent / held / off / failed).

The choices are saved in `<project>/.orch/push.json` and read on every push, so they apply
at once without a restart.

## No notifications arrive?

1. Check that ntfy.sh has them: open `https://ntfy.sh/<topic>/json?poll=1&since=6h` in a
   browser.
2. If the server has them but the app shows nothing, the subscription has stalled: remove the
   topic in the app, add it again, and set ntfy's battery usage to **Unrestricted** in
   Android → Apps → ntfy → Battery (some phones, e.g. OnePlus, otherwise kill it in the
   background).
