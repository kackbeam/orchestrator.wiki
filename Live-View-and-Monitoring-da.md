[English](Live-View-and-Monitoring)

# Live-visning og overvågning

Et modeltrin kan tage 20 minutter eller mere, før noget er "færdigt". Orchestratoren giver dig
flere måder at se, hvad der sker i mellemtiden.

## I browseren

**Live**-fanen på [websiden](Web-View-da) viser modellens tænkning, dens værktøjskald og en
to-do-liste, mens den skriver. Det er den nemmeste måde.

## I hovedterminalen

Med dsh-workeren (standard) viser terminalen, hvad workeren gør efter hvert trin:

```
[22:22:52]     ▸ write: tools\dc6.py
[22:26:50]     ▸ pwsh: python tools\dc6.py --check  [kontekst 21k/256k = 8%]
[22:27:08]     » RESULTAT: Round-trip OK for 40 filer ...
[22:27:08]     worker brugte 3 trin, største kontekst 21k af 256k (8%)
```

- `▸` er et værktøjskald (skriv en fil, kør en kommando …), `»` er tekst fra workeren, `✘` er en fejl.
- `[kontekst …]` er den kontekst, workeren havde ved sit sidste færdige trin. Vinduets størrelse
  kommer fra Ollama (den indlæste model); `ORCH_CONTEXT_MAX` overstyrer den.
- Alle hændelser gemmes i `.orch\logs\<task>-<attempt>.events.jsonl`.
- Med `--worker hermes` er der ingen live-visning; modelkald og tokens vises, når opgaven slutter.

Et livstegn hvert minut fortæller, hvad modellen laver:

```
worker arbejder ... 12 min · tænker · 3.412 tokens (19 tok/s) · "…last text"
worker arbejder ... 14 min · modellen læser prompten (2 min, intet output endnu)
⚠ modelkald #7 blev afbrudt af dsh efter 10.0 min (11800 tokens) – timeout?
```

Er der ikke kommet noget i mere end 90 sekunder, står der "stille i N min" og hvorfor.

Også planlæggerens kald har et livstegn: hvert minut siger loggen, hvor længe kaldet har
kørt, hvad det laver, og hvor mange tokens det har skrevet, fx `planlægning ... 12 min ·
skriver · 3.412 tokens`. Claude viser ikke sine tanker, så mens en Claude-planlægger endnu
ikke har skrevet noget, står der `tænker` i stedet for `venter`, og linjen tilføjer, hvor
længe de seneste tre færdige kald af samme slags tog i alt, fx `plejer at tage 16–28 min i
alt`; kald, der ikke skrev nogen tokens, tæller ikke med.

Mens workeren venter på en test, den har bestilt via [testbroen](Sandbox-Test-Bridge-and-Image-Tool-da), siger livstegnet hvert minut det i stedet for, hvad modellen laver, fx `worker arbejder ... 14 min · venter på testresultat · 2 min af op til 30 min`, og `venter på review af testen · 2 min`, mens testen reviewes. I Log-fanen på [websiden](Web-View-da) står sådan en linje som `venter på testresultat · 2 min af op til 30 min`.

## Se modellen skrive: `live`

```powershell
python orchestrator.py live <project>
```

Kør den i et ekstra PowerShell-vindue. Den følger den nyeste live-fil og skifter selv til næste
opgave; den viser også planlæggerens kald (planlægning, reviews, dokumentation, vurdering af
fejlede opgaver), mens planlæggeren skriver dem (DeepSeek, NVIDIA, Claude og lokale modeller).
Ctrl+C stopper kun visningen.

### Sådan virker det: live-proxyen

For lokale modeller starter orchestratoren en lille proxy mellem dsh og den lokale
modelserver (`liveproxy.py`) – Ollama, eller Strata når workeren kører på Strata. Den sender
alt uændret igennem og skriver samtidig modellens tekst – tænkning,
svar og værktøjskald – til `.orch\logs\<task>-<attempt>.live.txt`.
Planlæggerens kald går til `.orch\logs\planner-*.live.txt`. Når et modelkalds svar går i ring,
kan proxyen afbryde det og spørge igen med vagtens tip, i samme svar til workeren (højst to
gange pr. modelkald).

dsh's subagenter taler med modellen gennem den samme proxy. Deres modelkald skrives til den samme live-fil som kort mærket 🧩 subagent <navn>: <opgave>, og loggen får linjer, når en starter, kalder et værktøj, får sit svar eller bliver afbrudt (`🧩 subagent <navn> …`). Kald, der overlapper, skrives efter hinanden, så de ikke blandes, og hvert kald har sine egne tal for tokens og tid.

- Proxyen kobles på med `--patch .orch\logs\dsh-live.patch.yml`: en kopi af din headless-profils
  Ollama-afsnit, hvor kun adressen er ændret (for Strata føjes dens model til kopiens
  Ollama-modelliste). Din egen dsh-opsætning røres ikke. Samme overlay slår fem dele af dsh fra,
  som workeren ikke bruger – workflow-værktøjet, subagent-fork-værktøjet, browserværktøjet,
  mål-værktøjet og skill-værktøjet – så deres beskrivelser ikke kommer med i hvert modelkald
  (ca. 3.200 tokens). Er workerens egne subagenter slået fra, slår overlayet også
  subagentværktøjerne fra (`tool-subagent` og `tool-subagent-control`).
- Samme overlay hæver to dsh-grænser for Ollama til 60 minutter
  (`ORCH_DSH_MODEL_TIMEOUT_MIN`): hele kaldet (normalt 10 min) og tavshed i streamen (normalt
  5 min). Ollama sender et værktøjskald i ét stykke, når det er færdigt, så at skrive en stor fil
  betyder mere end 5 minutters tavshed – uden overlayet gav dsh op og startede trinnet forfra
  igen og igen.
- Proxyen sender et lille livstegn hvert 30. sekund. Lægger dsh på, lukker proxyen kaldet til
  Ollama, så modellen ikke bliver ved med at regne på et svar, ingen venter på.
- For et cloud-kald holder proxyen også øje med stilhed: har kaldet ikke givet noget nyt i
  `ORCH_STALL_S` (300 s), stopper den det og spørger igen i samme svar, når der ikke er sendt et
  halvt værktøjskald eller en halv hændelse til workeren; ellers får workeren en fejl og prøver
  selv igen. Er svaret allerede helt, slutter det bare. Livstegnskommentarer fra serveren tæller
  ikke som nyt. Sker det to gange i træk, flyttes opgaven til en anden model. En lokal model
  overvåges aldrig sådan.
- Et svars tekst streamer som normalt, men værktøjskaldene sendes først videre, når hele svaret
  er kommet, så en shell-kommando kan tjekkes først. En kommando, der ville stoppe programmer
  efter navn (`Stop-Process -Name`, `taskkill /IM`, `pkill`, `killall` …), erstattes med en
  besked om, at den blev blokeret – workerens harness ser den aldrig – og loggen siger
  🛡 blokeret. En subagent kan kun læse og søge: proxyen fjerner de andre værktøjer fra dens
  forespørgsler, og et kald til et af dem erstattes med en besked om, at det blev blokeret, på
  samme måde; workeren selv må gerne bruge dem alle. En subagent, som orchestratoren
  sender ud før en stor opgave, har en grænse for modelkald og tid: i det sidste kald, og når
  tiden til at svare er gået, er værktøjerne slået fra, og den får besked på at skrive sit
  endelige svar. Spejderen før en stor opgave skal svare efter 3 minutter i skyen (6 minutter
  i alt) eller efter 2½ minut med en lokal model (10 minutter i alt).
- For OpenCode Go sætter proxyen de headers på hvert kald, som udbyderen kræver (et
  programnavn og et samtale-id), og den bruges så også med `ORCH_NO_LIVE=1`, fordi dsh ikke
  sender dem; hvert worker-forsøg og hver subagent får sit eget samtale-id.
- `ORCH_NO_LIVE=1` slår proxyen fra (og de gamle dsh-grænser gælder igen), undtagen for
  OpenCode Go. Med en Strata-worker skrives overlayet stadig, uden proxyen, fordi profilen kun kender Ollama.
- Proxyen anslår tokens ud fra tekstens længde (ca. 4 tegn pr. token, mindst 1 pr. streamet
  stykke), fordi cloud-API'er som NVIDIA og DeepSeek ofte sender flere tokens pr. stykke og
  værktøjsargumenter i store klumper. Sender streamen modellens egen optælling
  (`usage.completion_tokens`), bruges den i stedet.
- Når et modelkald slutter, opsummerer proxyens sidste linje tokens, minutter og hastigheden
  (`tok/s`), fx `===== slut: 11800 tokens på 10.0 min (42 tok/s) =====`.
- `tok/s` vises kun, når modellen har genereret i mindst 3 sekunder. I et kort kald kommer meget
  af svaret i én klump til sidst, så tiden fra første til sidste stykke er alt for kort til at
  måle hastigheden; tallet udelades i stedet (i slutlinjen og i livstegnet).

## Kontekstforbrug

```powershell
node kontekst.mjs C:\path\to\project --watch
```

Viser model, brugte tokens af kontekstvinduet, trin og komprimeringer for den nyeste
dsh-session i projektet, hvert 30. sekund (uden `--watch`: én gang). Tallet opdateres efter
hvert trin, ikke mens modellen tænker.

## Logs

Alt ligger i `<project>\.orch\logs\` (ikke i git):

| Fil | Indhold |
|---|---|
| `orchestrator.log` | Kopi af konsollen (det, websidens Log-fane læser) |
| `<task>-<attempt>.*` | Prompt, svar, tænkning, testoutput, hændelser, live-tekst, kørsler via broen |
| `<task>-<attempt>.context.json` | Forsøgets worker, model og kontekststørrelse, og om modellen er skiftet siden sidste forsøg |
| `last-worker.json` | Sidste worker og model, så næste forsøg kan se, om modellen er skiftet |
| `scout-<task>-<base>.md` | Hjælperens oversigt før en stor opgave, gemt til senere forsøg på samme opgave |
| `planner-*.live.txt` | Planlæggerens kald, som de blev skrevet |
| `planner-context.json` | Hvor meget af sin kontekst planlæggeren brugte i det seneste kald, til planlægger-måleren på telefonen (reviews tæller ikke med) |
| `vision\` | Kopier af de billeder, billedmodellen så, med spørgsmål og svar (de nyeste 200 pr. projekt), vist fra 👁-linjen i loggen |
| `review-M<n>.md` | Milepæls-review |
| `cloud-usage.jsonl` | Hvert cloud-kald med tokens og anslået pris |
| `push-log.jsonl` | Hver push-besked og om den blev sendt |
