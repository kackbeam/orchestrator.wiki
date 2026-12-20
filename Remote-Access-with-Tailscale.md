[Dansk](Remote-Access-with-Tailscale-da)

# Remote Access with Tailscale

[Tailscale](https://tailscale.com) makes a private network between your own devices, so the
phone can reach the PC from anywhere – mobile data, work, holiday – without opening anything
in your router.

## Setup (once)

1. **PC:** install Tailscale (`winget install Tailscale.Tailscale` or tailscale.com/download)
   and sign in.
2. **Phone:** install Tailscale from the app store and sign in with the same account.
3. **PC:** run
   ```powershell
   tailscale serve --bg 8765
   ```
   `https://<pc-name>.<your-tailnet>.ts.net` now forwards to the web view on port 8765, with a
   real https certificate. The setting survives reboots. (The first time, Tailscale may ask
   you to enable HTTPS for your account via a link.)
4. Open the link with the key once on the phone (see below). After that the plain address
   is enough, and "Add to Home screen" gives it an icon.

The orchestrator detects the Tailscale address by itself and uses it in
[push notifications](Push-Notifications), so tapping a notification opens the page.

## Where is the link?

- **At start:** `run` and `web` print links, e.g. `Tailscale  https://<pc>.<tailnet>.ts.net/?k=…`.
- **The key alone:** `web-token.txt` in the orchestrator folder; the link is
  `https://<pc>.<tailnet>.ts.net/?k=<key>`. Keep it to yourself.
- **Opened once already:** the phone remembers the key – just type the address, or tap the
  home-screen icon or a notification.
- **Print the links again** without restarting: `python orchestrator.py web C:\path\to\project`
  (while a run is active it complains about the port, but the links are printed first).

## Phone already uses another VPN (e.g. Mullvad)

Android allows **one VPN at a time**, so Tailscale and Mullvad can't run together on the
phone. Options:

### A. Tailscale Funnel (works everywhere)

```powershell
tailscale funnel --bg 8765
```

The same address becomes reachable from the whole internet, so the phone reaches it through
Mullvad – no Tailscale needed on the phone. The page is still protected by the secret key
(without it: "no access"), and changes such as answers and pause also need the cookie. The
trade-off: the address is public and protection rests on the key alone.

Back to tailnet-only:

```powershell
tailscale funnel --https=443 off
tailscale serve --bg 8765
```

### B. Home Wi-Fi only

Enable **Local network sharing** in the Mullvad app and open `http://<pc-ip>:8765` directly.
Windows Firewall must allow port 8765.

### C. Mullvad through Tailscale

Tailscale sells Mullvad exit nodes as an add-on. Then only Tailscale runs on the phone, and
your internet traffic still leaves through Mullvad. It's a separate subscription bought via
Tailscale.

## Useful commands (on the PC)

If `tailscale` isn't found in PowerShell, use the full path:
`& "C:\Program Files\Tailscale\tailscale.exe" …`

| Command | What it does |
|---|---|
| `tailscale status` | Your devices and whether they're online |
| `tailscale ip -4` | The PC's Tailscale IP (100.x.x.x) |
| `tailscale serve status` | The https address and where it forwards (should be `http://127.0.0.1:8765`) |
| `tailscale funnel status` | Whether Funnel (public) is on |
| `tailscale serve --bg 8765` | Turn the address on (once) |
| `tailscale serve reset` | Turn it off |
| `tailscale up` / `tailscale down` | Connect / disconnect the PC |

Without `serve`, the page can also be reached at `http://<tailscale-ip>:8765`, but that needs
a firewall rule for port 8765. The `serve` address is easiest and uses https.

## When it doesn't work

| Symptom | Cause / fix |
|---|---|
| `ERR_CONNECTION_REFUSED` | You used `http://`. `tailscale serve` only answers on `https://`. Another computer must itself run Tailscale on the same account. |
| `HTTP ERROR 502` | Tailscale works, but the web view isn't running (it closes when the orchestrator stops, unless the shared page runs). Start `run`, or `web`. |
| "Ingen adgang" (no access) | The phone didn't send the key. Reload; if that doesn't help, open the `?k=…` link once more. |
| Page never loads | Tailscale is off on the phone or PC (`tailscale status`, `tailscale up`), or the PC is asleep. With Mullvad on, use Funnel. |
| Wrong or old page | `tailscale serve status` must point to port 8765. `netstat -ano \| findstr :8765` shows which process listens. |
