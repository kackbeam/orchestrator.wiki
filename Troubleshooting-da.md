[English](Troubleshooting)

# Fejlfinding

## Workeren

**Workeren kommer aldrig i gang / hvert forsøg ender med en serverfejl.**
Infrastrukturfejl (fx "SERVER: 502", "Ollama ikke tilgængelig" eller "Strata ikke tilgængelig")
tæller ikke som forsøg. Hvis Ollama er nede, venter orchestratoren og prøver igen (3 gange pr.
opgave) og sender én push-besked. Tjek at Ollama kører, og at modellen er hentet. Kører
workeren på Strata, og Strata ikke svarer, starter orchestratoren Strata igen og venter på
samme måde.

**dsh giver op ved lange trin og starter dem forfra.**
Når en stor fil skrives, er Ollama tavs i flere minutter. Live-proxyen hæver dsh's grænser til
60 minutter; har du slået den fra med `ORCH_NO_LIVE=1`, gælder de gamle grænser på 5/10 minutter.
Se [Live-visning](Live-View-and-Monitoring-da#sådan-virker-det-live-proxyen).

**Komprimering fejler med "no text summary content".**
Tænkemodellen brugte hele komprimeringsbudgettet på at tænke. Hæv komprimeringens
`maxTokens` i dsh-profilen (16384 virker).

**To ting på den samme lokale model er langsomme.**
Ollama sætter kald i kø, så en dsh-chat på samme model som workeren får begge til at vente.
Kør dem ikke samtidig.

**"ACCOUNT_SIGN_IN_REQUIRED" med DeepSeek.**
Login med DeepSeek-kontoen virker ikke i dsh's headless-tilstand. Brug en API-nøgle i
`DEEPSEEK_API_KEY`.

**Browser- eller emulatortests fejler inde i workeren.**
De kan ikke starte i sandkassen. Workeren skal bruge
[testbroen](Sandbox-Test-Bridge-and-Image-Tool-da).

**Mapper fra `tempfile.mkdtemp` kan ikke åbnes.**
Brug en mappe under `.tmp\`, lavet med `os.makedirs`.

## Orchestratoren

**Jeg har ændret `orchestrator.py` – skal jeg genstarte?**
Nej. Mellem opgaverne genstarter den kørende orchestrator sig selv med den nye kode (hvis den
kan kompileres). Se [Sådan virker det](How-It-Works-da).

**Snydevagten stopper ved noget harmløst.**
Fx ordet `fake` om bevidst forkerte testdata. En dommer (planlæggeren, eller Claude når
planlæggeren er lokal) afgør måske sagen selv; bliver du stadig spurgt, så svar `c` for at
committe alligevel, eller `a` for en analyse, hvis den ikke er analyseret endnu. Slå det fra
under ⚙ → Kontrol (`ORCH_GUARD_AUTO=0`). Se [Sikkerhed og snydevagten](Safety-and-the-Cheat-Guard-da).

**Jeg vil stoppe pænt.** `python orchestrator.py pause <project>` eller ⏸ på websiden.

**Websiden og kørslen forsvandt pludselig, uden fejl.**
Er de startet fra et andet program (fx en terminal eller Claude-appen), lukker Windows dem, når
det program lukkes eller genstarter. Start websiden via autostart-genvejen eller
`pythonw orchestrator.py web --wait`, og start projektet fra websiden.

## Websiden

**"Ingen adgang".** Browseren sendte ikke nøglen. Genindlæs; hjælper det ikke, så åbn
`?k=…`-linket én gang til (nøglen står i `web-token.txt`).

**Siden ser gammel ud.** Siderne genindlæser sig selv, når `webview.py` ændres – men en side,
der blev åbnet, før den funktion fandtes, skal genindlæses i hånden én gang.

**Kan ikke nås fra telefonen.** Se
[Fjernadgang med Tailscale](Remote-Access-with-Tailscale-da). Med en anden VPN på telefonen
(fx Mullvad) skal du bruge Tailscale Funnel.

**To servere svarer på port 8765.** Tjek med `netstat -ano | findstr :8765` og stop den
ekstra (`python orchestrator.py web --stop` stopper den fælles side).

## Beskeder

**Der kommer ingen push-beskeder.** Se [Push-beskeder](Push-Notifications-da).
Tjek også stille timer og hændelses-kontakterne under ⚙ → 🔔.
