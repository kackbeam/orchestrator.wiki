[English](Commands)

# Kommandoer

Alle kommandoer køres med `python orchestrator.py <command> …`.

```powershell
python orchestrator.py init   <project> --goal-file mål.md [--offset N]
python orchestrator.py run    <project> [--planner deepseek|nvidia|gemini|opencode|claude|local] [--worker dsh|hermes|claude] [--no-cloud | --cloud-only]
python orchestrator.py status <project>
python orchestrator.py pause  <project>
python orchestrator.py svar   <project> <text>
python orchestrator.py ønske <project> <text>
python orchestrator.py tip    <project> [--planner deepseek|nvidia|gemini|opencode|claude|local]
python orchestrator.py live   <project>
python orchestrator.py web    [<project>] [--port N] [--wait] [--stop] [--restart]
python orchestrator.py notify
python orchestrator.py doctor [<project>]

python bench.py planner --kind deepseek|claude|nvidia|gemini|opencode|local [--model M] [--cases quick|full]
python bench.py worker  --kind cloud|nvidia|gemini|opencode|local [--model M] [--cases quick|full]

python speed_test.py [--runs N] [--models a,b] [--local] [--local-model M]
```

## init

Laver `<project>\.orch\` med målet.

| Valg | Betydning |
|---|---|
| `--goal-file FILE` | Målfilen (se [Skriv en målfil](Writing-a-Goal-File-da)). |
| `--offset N` | N milepæle er allerede lavet uden orchestratoren; nummereringen fortsætter ved M(N+1). |

## run

Planlægger, udfører, tester og committer, indtil du stopper den, eller den spørger dig om noget.
Starter også [websiden](Web-View-da) på port 8765.

Kun én `run` ad gangen pr. projekt: en låsefil `.orch\RUN.lock` holder supervisorens pid, og en
anden `run` på samme projekt siger, at den allerede kører. En forældet lås fra en dræbt proces
ryddes op automatisk. Kun ét projekt kører ad gangen: en `run` i en terminal afvises, mens et
andet projekt kører, og siger, at du skal sætte det på pause først eller sætte projektet i kø
på websiden.

| Valg | Betydning |
|---|---|
| `--planner deepseek` | Standard. DeepSeek (`DEEPSEEK_API_KEY`). Cloud-workerens udbyderindstilling ændrer ikke planlæggeren. |
| `--planner nvidia` | NVIDIA NIM (`NVIDIA_API_KEY`), som standard med Nemotron 3.5 Super 120B (`ORCH_NVIDIA_PLANNER_MODEL` ændrer den). Reviews bruger stadig DeepSeek. |
| `--planner gemini` | Google Gemini (`GEMINI_API_KEY`), som standard med Gemini 3.8 Flash (`ORCH_GEMINI_PLANNER_MODEL` ændrer den). Den har en gratis kvote med loft pr. minut og pr. dag; ved minutgrænsen venter kaldet, så længe Google beder om, og ved dagens grænse fejler det. Reviews bruger stadig DeepSeek. |
| `--planner opencode` | OpenCode Go (`OPENCODE_GO_API_KEY`), som standard med `deepseek-v4.1-flash` (`ORCH_OPENCODE_PLANNER_MODEL` ændrer den). Det er et abonnement med loft pr. 5 timer, uge og måned; når loftet er nået, planlægger DeepSeek i stedet. Reviews bruger stadig DeepSeek. |
| `--planner claude` | Claude via Claude Code CLI (abonnement), med `ANTHROPIC_API_KEY` som reserve. Model fra `ORCH_CLAUDE_MODEL`: `opus`, `sonnet` eller `haiku`; tom = Claude Codes egen standard. |
| `--planner local` | Lokal model i Ollama (`ORCH_LOCAL_MODEL`). |
| `--worker dsh` | Standard. DeepSeek Harness, headless-profil. |
| `--worker hermes` | Hermes Agent (`hermes -z`), med `qwen4-35b-64k:latest` og Ollama-udbyderen fra Hermes' `config.yaml` som standard. |
| `--worker claude` | Claude Code (`claude -p`, abonnement) til alle opgaver; modellen `opus` eller `haiku` fra `ORCH_CLAUDE_WORKER_MODEL` (standard Opus). DeepSeek bruges så kun til reviews. |
| `--no-cloud` | Alt kører lokalt; ingen cloud-worker og ingen reviews i skyen. |
| `--cloud-only` | Alle opgaver kører på cloud-workeren. |

Indstillinger gemt på websiden vinder over disse flag.

## status

Viser den aktuelle milepæl, dens opgaver og deres status.

## pause

Stopper efter den opgave, der kører nu (den gøres færdig og committes først). På websiden
tilbyder **⏸**-knappen også *efter denne milepæl* og *på et bestemt tidspunkt* (ingen ny opgave
starter efter det tidspunkt), mens **⛔ Nødstop** (tryk to gange med 1–5 sekunders mellemrum)
stopper kørslen med det samme uden at gøre den aktuelle opgave færdig. Det samme som at lægge
en tom fil `PAUSE` eller `PAUSE.txt` i `<project>\.orch\`. En PAUSE-fil, der allerede ligger der,
når `run` starter, fjernes som forældet; kan den ikke slettes, advarer kørslen om, at den stopper
kørslen igen, og at du skal slette den. En PAUSE-fil, der ikke kan slettes (fx låst eller
skrivebeskyttet), holder kørslen på pause alligevel, og loggen siger, at den skal slettes;
bliver den fjernet på websiden først, er pausen fortrudt, og kørslen fortsætter. `run` fortsætter med næste opgave.

## svar

Svarer på et ventende spørgsmål fra et andet vindue, fx `python orchestrator.py svar C:\proj j`.
Websiden bruger samme mekanisme.

## ønske

Ønske om en ny funktion (`onske` og `wish` virker også), fx
`python orchestrator.py ønske C:\proj "Mulighed for at udskrive loggen som PDF"`. Ønsket gemmes i
`.orch\WISHES.json`, og planlæggeren tager det med i næste milepæl og planlægger opgaver med
kode, test og dokumentation til det. Ved godkendelsen bliver hvert ønske planlagt (og skrevet
ind i projektets mål, så det bliver ved med at virke). Var der ikke plads i milepælen, venter
det og kommer selv med i næste milepæl (højst tre gange i træk); kan det ikke lade sig gøre,
bliver det udsat med en begrundelse og en push. Når milepælen er færdig, markeres ønsket som
udført. Du kan også sende og styre ønsker på
[websiden](Web-View-da) med knappen **💡 Ønske**. Uden tekst viser kommandoen listen over ønsker
med deres status.

## tip

Beder planlæggeren om ét konkret tip til projektet eller til måden orchestratoren kører på,
ud fra projektets nuværende tilstand og den seneste log. Svaret gemmes i
`.orch\PLANNER_TIP.json` (ikke i git) og vises i **📝 Tip**-vinduet på
[websiden](Web-View-da). Et tip fra kommandolinjen bliver kun vist. Et tip, der er bestilt på
websiden, sendes til workeren, så snart det er klar, medmindre det ikke handler om kodningen,
eller workeren er gået i gang med en anden opgave imens; du kan fortryde det, til workeren har
set det, og arket viser så **📨 Send planlæggerens tip til workeren** og **✏️ Rediger først**.
Tippet kommer med en kort forklaring og en foreslået besked til workeren. Med en lokal
planlægger svarer Strata også på tippet, når workeren kører på Strata.

Kører der en opgave, er et tip, der bedes om på websiden, i stedet et tjek af workeren:
planlæggeren ser opgaven, workerens seneste trin, ændringerne indtil nu og testens output og
vurderer, om workeren er på rette kurs, kører i ring eller er på vildspor. Er den på rette
kurs, får den ingen besked; ellers sendes tippet med det samme som før.

| Valg | Betydning |
|---|---|
| `--planner …` | Hvilken planlægger der svarer: `deepseek`, `nvidia`, `gemini`, `opencode`, `claude` eller `local`. Standard er planlæggeren, der er gemt i projektets indstillinger, ellers DeepSeek. |

Det valgfrie spørgsmål sættes i miljøvariablen `ORCH_TIP_QUESTION`; tom = det vigtigste tip lige
nu. På websiden skriver du spørgsmålet i vinduet.

## live

Viser det nyeste modeloutput i terminalen, mens det skrives – workerens tænkning, tekst og
værktøjskald, og planlæggerens kald. Se [Live-visning og overvågning](Live-View-and-Monitoring-da).

## web

Starter websiden alene.

| Form | Betydning |
|---|---|
| `web <project>` | Webside for ét projekt, fx når intet kører, eller for at skrive linkene igen. |
| `web` | Den fælles side for alle projekter. Den starter igen af sig selv, hvis den lukkes (se `autostart.ps1`). |
| `web --wait` | Start den fælles side; er porten optaget (en `run` ejer den), venter den og tager over, når den slutter. |
| `web --stop` | Stop den fælles side. Den bliver stoppet, til du selv starter den; projekter, der kører, fortsætter. |
| `web --restart` | Genstart den fælles side; projekter, der kører, fortsætter. |
| `--port N` | En anden port end 8765. |

## notify

Sætter [push-beskeder](Push-Notifications-da) op og tester dem. Første kørsel laver et tilfældigt
emne i `notify.txt`; næste kørsel sender en testbesked.

## doctor

Tjekker opsætningen uden at starte en kørsel. Den skriver ✔ for hvert punkt, der virker, og ⚠
for hver advarsel: Python-version, git, PowerShell, dsh, Ollama, cloud-udbyderen (navn,
basis-URL og om dens nøgle er sat), Claude hvis tilgængelig, headless-dsh-profilen, webporten,
webnøglen og registrerede projekter. Med et projekt tjekker den også projektets plan, viser næste
milepæl og opgave og siger, om en kørsel allerede er aktiv.

## bench.py (modeltest)

Giver en planlægger- eller worker-model faste testopgaver, giver point og føjer resultatet til
resultattavlen på websiden. Se [Modeltest](Model-Test-da).

| Valg | Betydning |
|---|---|
| `planner` / `worker` | Hvad der testes. |
| `--kind` | Planlægger: `deepseek`, `claude`, `nvidia`, `gemini`, `opencode` eller `local`. Worker: `cloud`, `nvidia`, `gemini`, `opencode` eller `local`. `deepseek` og `cloud` bruger altid DeepSeek, uanset cloud-worker-indstillingen; `nvidia` bruger NVIDIA NIM; `gemini` bruger Google Gemini; `opencode` bruger OpenCode Go. |
| `--model M` | Ollama-modellen (for `local`), NVIDIA-modellen (for `nvidia`: `nvidia/nemotron-3-ultra-550b-a55b`, `nvidia/nemotron-3.5-super-vl-120b-a12b`, `qwen/qwen4-35b-a3b` eller `thinkingmachines/inkling-2-mini`; valgfri for planlæggeren, som har Nemotron 3.5 Super 120B som standard), Gemini-modellen (for `gemini`, krævet for både planlægger og worker: `gemini-3.8-flash`, `gemini-helium`, `gemini-4-hydrogen`, `gemini-3.6-flash`, `gemini-3.5-flash-lite` eller `gemini-3.1-flash-lite`), OpenCode Go-modellen (for `opencode`, krævet for både planlægger og worker: `deepseek-v4.1-flash`, `glm-5.3`, `glm-5.3-flash`, `kimi-k3.1-pro`, `hy4-flash` eller `mimo-v2.6-flash`), eller en bestemt DeepSeek-model; med `--kind claude` vælger den `opus`, `sonnet` eller `haiku` (tom = Claude Codes standard); navne må indeholde `/` og `@`. |
| `--cases quick` | Standard: kun den lette opgave. `full`: alle opgaver (tre planlægger-opgaver, fem worker-opgaver). |

Til en test med `--kind local` kan `--model` også være en Strata-model (`strata-qwen4-35b-128k` eller `strata-glimmer-1.5-abliterated-128k`), som planlægger eller worker, når Strata er installeret.

## speed_test.py (hastighedstest)

Måler, hvor hurtigt modeller skriver, adskilt fra [modeltesten](Model-Test-da): den samme prompt
(en lang dansk tekst om, hvordan en elkedel virker) streames til hver model, som standard 3
gange, uden værktøjer og uden bedømmelse (højst 600 tokens pr. kørsel). Den dækker DeepSeek
(`deepseek-flash`), NVIDIA NIM-modellerne, Gemini-modellerne og OpenCode Go-modellerne, og med `--local` også en lokal
Ollama-model (`qwen4-35b-128k:latest` som standard). Gemini tænker uden at streame det, så dens
tænkning får plads og ikke tælles med i farten. Hver kørsel føjes til `bench\speed_results.jsonl`, og
gennemsnittet i tokens/s pr. model skrives til sidst. En model, der ikke svarer inden for 90
sekunder, tæller som en fejlet kørsel, og dens resterende kørsler springes over. Har Strata en model indlæst, slipper den grafikkortet først. Samme test kan
startes under ⚙ på [websiden](Web-View-da).

| Valg | Betydning |
|---|---|
| `--runs N` | Kørsler pr. model (standard 3). |
| `--models a,b` | Kun disse modeller, efter modelnavn. |
| `--local` | Test også en lokal model via Ollama. |
| `--local-model M` | Hvilken Ollama-model `--local` bruger (standard `qwen4-35b-128k:latest`). |

## reverse.py (reverse engineering)

Pakker et program ud eller oversætter det og laver et nyt projekt til at analysere det. Se
[Reverse engineering](Reverse-Engineering-da).

```powershell
python reverse.py create FIL [FIL ...] "SPØRGSMÅL" [--name NAVN] [--root MAPPE] [--planner ART[:MODEL]] [--worker ART[:MODEL]] [--rules TEKST] [--local]
python reverse.py install VÆRKTØJ
python reverse.py tools
```

| Kommando | Gør |
|---|---|
| `create` | Pakker eller oversætter programmerne ind i et nyt projekt. Én eller flere filer (op til 20) bliver til ét projekt med ét spørgsmål; de skal være af samme slags. Amiga-disketter (.adf) og -programmer virker også. `--name` sætter projektnavnet (standard `re-<filnavn>`); `--root` sætter arbejdsmappen som en hel sti (fx `C:\Analyser`), hvor projektet får sin egen undermappe, og tom lægger det ved siden af orchestratoren; `--planner` vælger planlæggeren, der starter analysen: `deepseek`, `claude` (med `:opus`, `:sonnet` eller `:haiku`), `nvidia` (med `:model`), `gemini` (med `:model`), `opencode` (med `:model`) eller `local` (med en valgfri `:model`); `--worker` vælger workeren, der løser opgaverne: `deepseek`, `claude` (med `:opus` eller `:haiku`; standard `opus`), `nvidia:model`, `gemini:model`, `opencode:model` eller `local` (med en valgfri `:model`); `--rules` giver dine egne regler til workeren (højst 4000 tegn), gemt som `worker_extra_rules` i det nye projekt; `--local` bruger kun den lokale model, så intet af koden sendes til skyen, og vinder over `--planner` og `--worker` (en lokal model valgt med `--planner local:model` eller `--worker local:model` beholdes); snyd-vagten spørger dig så hver gang. |
| `install` | Henter et af værktøjerne: `7zip`, `ilspy`, `jadx`, `ghidra`, `jdk` eller `rea`. |
| `tools` | Viser værktøjerne med hvad de gør, hvor de kommer fra, og om de findes. |

Websiden starter de samme kommandoer i baggrunden.

## Hjælpescripts

| Kommando | Hvad den gør |
|---|---|
| `.\autostart.ps1` | Lægger den fælles webside i Windows' Start-mappe og laver en opgave i Windows' Opgavestyring, der starter den igen inden for et minut, hvis den lukkes. |
| `.\autostart.ps1 -Remove` | Fjerner begge dele igen. |
| `node kontekst.mjs <project> [--watch]` | Model, brugt kontekst, trin og komprimeringer i den nyeste dsh-session. |
| `python speed_test.py` | Hastighedstest: samme prompt, 3 kørsler pr. model, ingen værktøjer; gennemsnit i tokens/s. |
| `python docs_sync.py --install` | Lægger post-commit- og post-merge-hooks i `.git/hooks`, der opdaterer README og wikien efter hvert commit, merge og pull i hovedmappen med DeepSeek; en eksisterende hook, der ikke er docs_sync, får lov at ligge. I et git-worktree gør den intet. `--uninstall` fjerner hookene igen, `--dry-run` viser rettelserne uden at skrive eller hente wikien. |
| `python check.py` | Tjekker Python-syntaks, sidens JavaScript og alle tests parallelt. `--install` kører det før hvert commit som git-hook; `--uninstall` fjerner hooken igen. |

Spring én commit over med `ORCH_DOCS_SYNC=0`, eller slå det fra for altid med en tom fil
`.docs-sync-off` i orchestrator-mappen.
