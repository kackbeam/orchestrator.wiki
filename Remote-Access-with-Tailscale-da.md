[English](Remote-Access-with-Tailscale)

# Fjernadgang med Tailscale

[Tailscale](https://tailscale.com) laver et privat netværk mellem dine egne enheder, så
telefonen kan nå pc'en hvor som helst – mobildata, arbejde, ferie – uden at du åbner noget i
din router.

## Opsætning (én gang)

1. **Pc:** installer Tailscale (`winget install Tailscale.Tailscale` eller tailscale.com/download)
   og log ind.
2. **Telefon:** installer Tailscale fra app-butikken og log ind med samme konto.
3. **Pc:** kør
   ```powershell
   tailscale serve --bg 8765
   ```
   `https://<pc-name>.<your-tailnet>.ts.net` sender nu videre til websiden på port 8765, med et
   rigtigt https-certifikat. Indstillingen overlever genstarter. (Første gang kan Tailscale bede
   dig slå HTTPS til for din konto via et link.)
4. Åbn linket med nøglen én gang på telefonen (se nedenfor). Derefter er den almindelige
   adresse nok, og "Føj til startskærm" giver den et ikon.

Orchestratoren finder selv Tailscale-adressen og bruger den i
[push-beskeder](Push-Notifications-da), så siden åbner, når du trykker på en besked.

## Hvor er linket?

- **Ved start:** `run` og `web` skriver links, fx `Tailscale  https://<pc>.<tailnet>.ts.net/?k=…`.
- **Kun nøglen:** `web-token.txt` i orchestrator-mappen; linket er
  `https://<pc>.<tailnet>.ts.net/?k=<key>`. Hold det for dig selv.
- **Allerede åbnet én gang:** telefonen husker nøglen – skriv bare adressen, eller tryk på
  ikonet på startskærmen eller en besked.
- **Skriv linkene igen** uden genstart: `python orchestrator.py web C:\path\to\project`
  (mens en kørsel er aktiv, klager den over porten, men linkene skrives først).

## Telefonen bruger allerede en anden VPN (fx Mullvad)

Android tillader **én VPN ad gangen**, så Tailscale og Mullvad kan ikke køre samtidig på
telefonen. Muligheder:

### A. Tailscale Funnel (virker overalt)

```powershell
tailscale funnel --bg 8765
```

Samme adresse kan nu nås fra hele internettet, så telefonen når den gennem Mullvad – uden
Tailscale på telefonen. Siden er stadig beskyttet af den hemmelige nøgle (uden den: "ingen
adgang"), og ændringer som svar og pause kræver også cookien. Ulempen: adressen er offentlig,
og beskyttelsen hviler alene på nøglen.

Tilbage til kun tailnet:

```powershell
tailscale funnel --https=443 off
tailscale serve --bg 8765
```

### B. Kun hjemme-wifi

Slå **Deling på lokalt netværk** til i Mullvad-appen og åbn `http://<pc-ip>:8765` direkte.
Windows Firewall skal tillade port 8765.

### C. Mullvad gennem Tailscale

Tailscale sælger Mullvad-exit-noder som tilkøb. Så kører kun Tailscale på telefonen, og din
internettrafik går stadig ud gennem Mullvad. Det er et separat abonnement, købt via Tailscale.

## Nyttige kommandoer (på pc'en)

Findes `tailscale` ikke i PowerShell, så brug den fulde sti:
`& "C:\Program Files\Tailscale\tailscale.exe" …`

| Kommando | Hvad den gør |
|---|---|
| `tailscale status` | Dine enheder og om de er online |
| `tailscale ip -4` | Pc'ens Tailscale-IP (100.x.x.x) |
| `tailscale serve status` | https-adressen og hvor den sender hen (skal være `http://127.0.0.1:8765`) |
| `tailscale funnel status` | Om Funnel (offentlig) er slået til |
| `tailscale serve --bg 8765` | Slå adressen til (én gang) |
| `tailscale serve reset` | Slå den fra |
| `tailscale up` / `tailscale down` | Forbind / afbryd pc'en |

Uden `serve` kan siden også nås på `http://<tailscale-ip>:8765`, men det kræver en
firewallregel for port 8765. `serve`-adressen er nemmest og bruger https.

## Når det ikke virker

| Symptom | Årsag / løsning |
|---|---|
| `ERR_CONNECTION_REFUSED` | Du brugte `http://`. `tailscale serve` svarer kun på `https://`. En anden computer skal selv køre Tailscale på samme konto. |
| `HTTP ERROR 502` | Tailscale virker, men websiden kører ikke (den lukker, når orchestratoren stopper, medmindre den fælles side kører). Start `run` eller `web`. |
| "Ingen adgang" | Telefonen sendte ikke nøglen. Genindlæs; hjælper det ikke, så åbn `?k=…`-linket én gang til. |
| Siden indlæses aldrig | Tailscale er slået fra på telefonen eller pc'en (`tailscale status`, `tailscale up`), eller pc'en sover. Med Mullvad slået til, brug Funnel. |
| Forkert eller gammel side | `tailscale serve status` skal pege på port 8765. `netstat -ano \| findstr :8765` viser, hvilken proces der lytter. |
