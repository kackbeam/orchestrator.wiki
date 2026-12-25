[Dansk](Push-Notifications-da)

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
| A wish is put off, so you must choose (it cannot be done, or there was no room three times in a row) | on |
| The daily DeepSeek budget is used up (once a day) | on |

If the [web view](Web-View) is reachable via Tailscale, tapping a notification opens it.

## Answering from the notification

When a question waits, its choices (e.g. *Ja* / *Commit*) are buttons in the notification – at
most three. Each button carries a one-time code that only exists while that question waits;
the web view's key is never in the message. This needs an https address for the web view
(Tailscale, or `ORCH_WEB_URL`).

## Morning report

Every morning at a time you choose (default 07:00) you get one push with the night's result
across all projects: tasks passed and failed, cloud cost and whether anything is waiting for
you. The same summary is a card at the top of the web view. It's only sent when something
happened. Switch it on or off and set the time under **⚙ → 🔔 Push-beskeder → Morgenrapport**.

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
