[English](Configuration)

# Konfiguration

Indstillinger kommer fra tre steder, det stærkeste først:

1. **Websiden** – ⚙ på [websiden](Web-View-da), gemt pr. projekt i `.orch/settings.json`.
   Bruges mellem opgaverne; orchestratoren genstarter sig selv for at bruge dem.
2. **`run`-flag** – `--planner`, `--worker`, `--no-cloud`, `--cloud-only`.
3. **Miljøvariabler** – nedenfor. Sæt dem med `setx NAME value` (ny terminal bagefter) eller for
   én session med `$env:NAME = "value"`.

## Nøgler

| Variabel | Betydning |
|---|---|
| `DEEPSEEK_API_KEY` | DeepSeek: planlægger, reviews og cloud-workeren, når dens udbyder er DeepSeek |
| `NVIDIA_API_KEY` | NVIDIA NIM: cloud-workeren med `ORCH_CLOUD_PROVIDER=nvidia`, og `--planner nvidia` |
| `GEMINI_API_KEY` | Google Gemini: cloud-workeren med `ORCH_CLOUD_PROVIDER=gemini`, test-reviewet med `ORCH_TEST_REVIEWER=gemini`, og `--planner gemini` |
| `OPENCODE_GO_API_KEY` | OpenCode Go: cloud-workeren med `ORCH_CLOUD_PROVIDER=opencode`, test-reviewet med `ORCH_TEST_REVIEWER=opencode`, og `--planner opencode` |
| `ANTHROPIC_API_KEY` | Reserve til `--planner claude` og Claude-analysen (hvis Claude Code ikke er logget ind). Den sendes ikke til Claude Code CLI, som altid kører på dit abonnement |

## Planlægger

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_DEEPSEEK_MODEL` | `deepseek-flash` | Planlæggerens model |
| `ORCH_NVIDIA_PLANNER_MODEL` | `nvidia/nemotron-3.5-super-vl-120b-a12b` | Planlæggerens model med `--planner nvidia` |
| `ORCH_GEMINI_PLANNER_MODEL` | `gemini-3.8-flash` | Planlæggerens model med `--planner gemini` |
| `ORCH_OPENCODE_PLANNER_MODEL` | `deepseek-v4.1-flash` | Planlæggerens model med `--planner opencode` |
| `ORCH_CLAUDE_MODEL` | Claude Codes standard | Planlæggerens model med `--planner claude`, modellen til Claude-analysen og til Claude Code-workeren ved eskalering: `opus`, `sonnet` eller `haiku`, sendt til Claude Code CLI som `--model`. Tom = Claude Codes egen standard |
| `ORCH_DEEPSEEK_MAX_TOKENS` | 131072 | Højst antal output-tokens pr. planlægningskald |
| `ORCH_DEEPSEEK_RETRIES` | 4 | Nye forsøg ved forbigående DeepSeek-fejl (429/5xx/netværk), med stigende ventetid; 400/401 fejler med det samme |
| `ORCH_LOCAL_MODEL` | `qwen4-35b-64k:latest` | Model til `--planner local` |
| `ORCH_PLANNER_EFFORT` | | Hvor meget planlæggeren tænker, når den planlægger en milepæl: `off`, `low`, `medium`, `high`, `max` (⚙ → Planlægger-tænkning). Virker med DeepSeek, Claude, NVIDIA, Gemini, OpenCode Go og lokale modeller. En model uden niveauet bruger sit nærmeste, og afviser udbyderen det, planlægges der med modellens egen standard. Tom = modellens egen standard |

## Worker

| Variabel | Standard | Betydning |
|---|---|---|
| `DSH_CMD` | dsh i DeepSeek Harness | Sti til `dsh` |
| `ORCH_DSH_MODEL` | headless-profilens standard | Lokal model til dsh-workeren |
| `ORCH_STRATA_PORT` | `8090` | Porten, Strata svarer på |
| `ORCH_HERMES_MODEL` | `qwen4-35b-64k:latest` | Model til `--worker hermes` |
| `ORCH_HERMES_PROVIDER` | Ollama-udbyderen i Hermes' `config.yaml` | Udbyder til `--worker hermes`. Orchestratoren leder i Hermes' `config.yaml` efter en udbyder, der peger på Ollama på den lokale maskine; findes ingen, vælger Hermes selv, og det kan være i skyen, og kørslen advarer |
| `ORCH_WORKER_EFFORT` | | Hvor meget workeren tænker: `off`, `low`, `medium`, `high`, `max` (⚙ → Worker-tænkning). Virker med lokale modeller (Ollama, Strata, Hermes), Claude Code og cloud-modellerne. En model uden niveauet bruger sit nærmeste, og afviser serveren det, spørges der igen uden. Et lavere niveau gælder ikke svære opgaver, der sendes videre til skyen eller Claude. Tom = modellens egen standard. Det gamle navn `ORCH_CLOUD_EFFORT` virker stadig |
| `ORCH_WORKER_TIMEOUT_MIN` | 150 (dsh) / 90 (hermes) | Højst antal minutter pr. worker-forsøg. En dsh-worker, der er ved at skrive, når tiden er gået, får en tredjedel mere, mindst 10 minutter, én gang pr. forsøg |
| `ORCH_CLAUDE_ESCALATE_AFTER` | 3 | Efter så mange fejlede forsøg på én opgave (dsh-worker) kører næste forsøg på Claude Code (`claude -p`, abonnement), hvis `claude` er installeret. `0` = aldrig |
| `ORCH_CLAUDE_WORKER_MODEL` | `opus` | Claude Code-modellen når Claude er worker til alle opgaver (`--worker claude`): `opus` eller `haiku` |
| `ORCH_LOOP_ABORT` | 8 | Stopper workeren, når den kalder samme værktøj med samme argumenter så mange gange i træk, eller skifter frem og tilbage mellem de samme to kald i så mange runder; forsøget tæller som fejlet. Et tip fra vagten får først nogle kald til at virke; det dobbelte af grænsen stopper altid, og gentagen venten på et baggrundsjob (`job_output`, `wait_agent`) stopper først ved fem gange grænsen, og kun når den samme venten også har varet mindst 30 minutter. `0` = aldrig |
| `ORCH_WORKER_EXTRA_RULES` | | Dine egne ekstra regler, sat sidst i hver worker-prompt fra næste forsøg (sættes også på Orchestrator-fanen) |
| `ORCH_SCOUT` | til | `0` slår den fra; orchestratoren sender så ikke selv en hjælper ud før en stor opgave. Den har en kontakt under ⚙ og på Crew-fanen (kun med dsh-workeren) |
| `ORCH_SCOUT_MIN_KB` | 50 | Hvor mange KB tekst opgavens filer skal fylde, før den hjælper sendes ud |
| `ORCH_SUBAGENTS` | til | `0` slår workerens egne subagenter fra: den får så slet ikke værktøjerne og ingen regel om dem. Den har en kontakt under ⚙ og på Crew-fanen (kun med dsh-workeren). Spejderen har sin egen kontakt |
| `ORCH_CRAFT_ANYTHING` | 0 | `1` giver workeren Craft Anythings læseværktøjer til programmer (dsh og Claude, ikke Hermes; kun filer i projektmappen; kræver, at Craft Anything er installeret). Til i nye reverse engineering-projekter, ikke for Amiga-programmer |
| `ORCH_WORKER_CONTEXT_K` | worker-modellens egen: en valgt model sin egen, ellers 256 (dsh) / 64 (hermes) | Workerens kontekst i k tokens, som den oplyses i prompterne |
| `ORCH_DSH_MODEL_TIMEOUT_MIN` | 60 | Højst antal minutter pr. modelkald fra dsh til den lokale modelserver (Ollama eller Strata, via live-proxyen) |
| `ORCH_NO_LIVE` | | `1` slår live-proxyen fra (undtagen for OpenCode Go, som har brug for den til sine headers) |
| `ORCH_CONTEXT_MAX` | fra Ollama | Kontekstvinduets størrelse, som vises i live-visningen |
| `ORCH_SNAPSHOT` | 1 | `0` slår git-snapshot af arbejdskopien før hvert worker-forsøg fra (`refs/orch/<task>/<attempt>`); HEAD røres ikke |
| `ORCH_TEST_RECHECK` | `auto` | Kør beståede tests igen: `auto` (efter en tidligere fejl), `always`, `never` |
| `ORCH_TEST_ALLOW` | | Kommasepareret liste over programmer, en test må starte, fx `python,node`; tests, der starter noget andet, afvises, også via testbroen. Tom = alle tilladt |

## Testkørsel

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_TEST_TIMEOUT_MIN` | 30 | Højst antal minutter for én kørsel af en opgaves test |
| `ORCH_POWERSHELL` | `powershell` | PowerShell-program, der bruges til at køre tests |
| `ORCH_RED_TEST` | | `1`: når en opgave tilføjer eller ændrer testfiler, køres testen på tilstanden før opgavens ændringer; består den allerede der, går opgaven én gang tilbage til workeren |
| `ORCH_TEST_REUSE` | 1 | `0` slår genbrug af workerens sidste beståede kørsel via broen som sluttest fra (bruges kun, når intet i projektet er ændret siden) |
| `ORCH_TEST_KEYS` | | Navne på API-nøgler, som projektets tests gerne må få alligevel, adskilt af komma |

## Sky

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_CLOUD_PROVIDER` | `deepseek` | Cloud-workerens API: `deepseek`, `nvidia` (NVIDIA NIM), `gemini` (Google Gemini) eller `opencode` (OpenCode Go). Planlæggeren vælges for sig, og milepæls- og fejl-reviews bruger DeepSeek som standard, worker-karakteren bruger Claude og vagten planlæggeren, mens hver kan få sin egen model; test-reviewet kan bruge Claude, NVIDIA, Gemini eller en lokal model |
| `ORCH_NO_FALLBACK` | | `1`: intet automatisk skift fra NVIDIA, Gemini eller OpenCode Go til DeepSeek, når de er nede, Geminis dagskvote er brugt op eller Go-loftet er nået, ingen OpenCode Go-planlægger falder tilbage til DeepSeek, og en opgave bliver på en cloud-model, der er for langsom |
| `ORCH_SLOW_WAIT_S` | 60 | En cloud-model, der venter mindst så mange sekunder med sit første output fire kald i træk, er for langsom: opgaven flyttes til en anden model, og forsøget tæller ikke med. Det kan også være lokal Strata ved kun sky. `0` = aldrig |
| `ORCH_STALL_S` | 300 | Et cloud-kald, der ikke har givet noget nyt i så mange sekunder, stoppes og spørges igen af live-proxyen; sker det to gange i træk, flyttes opgaven til en anden model. `0` = aldrig |
| `ORCH_CLOUD_BASE_URL` | efter udbyder | Cloud-API'ets basis-URL, uden `/` til sidst |
| `ORCH_CLOUD_API_KEY` | | Nøglen direkte, i stedet for miljøvariablen |
| `ORCH_CLOUD_API_KEY_ENV` | efter udbyder | Navnet på variablen med cloud-nøglen (`DEEPSEEK_API_KEY` / `NVIDIA_API_KEY` / `GEMINI_API_KEY` / `OPENCODE_GO_API_KEY`) |
| `ORCH_CLOUD_ONLY` | | `1`: alle opgaver i skyen |
| `ORCH_CLOUD_MODEL` | `deepseek-flash` (DeepSeek) / `nvidia/nemotron-3.5-super-vl-120b-a12b` (NVIDIA) / `gemini-3.8-flash` (Gemini) / `deepseek-v4.1-flash` (OpenCode Go) | Cloud-workerens model |
| `ORCH_CLOUD_MAX_TOKENS` | 131072 (DeepSeek) / 65536 | Højst antal output-tokens pr. cloud-kald. Cloud-workeren får højst 65.536, så dsh beholder mere af konteksten til opgaven; sætter du selv variablen, gælder den også for workeren |
| `ORCH_CLOUD_MAX` | 4 | ☁-opgaver pr. milepæl |
| `ORCH_CLOUD_CONTEXT_K` | 256 | Den kontekst dsh planlægger efter |
| `ORCH_CLOUD_PRICES` | DeepSeeks priser | Overstyr eller tilføj priser som JSON: `{"flash": [cache hit, cache miss, output], ...}` i USD pr. 1M tokens; modelnavnet matches på en delstreng, `flash` og `pro` er reserve. DeepSeeks indbyggede priser gælder kun DeepSeek; loggen viser *gratis* for NVIDIA, *på Go-abonnementet* for OpenCode Go og *pris ukendt* for andre udbydere |
| `ORCH_CLOUD_POOL` | | Cloud-modelpulje som JSON: en liste af `{"provider", "model"}` med udbyder `deepseek`, `nvidia`, `gemini` eller `opencode` (sættes også på Orchestrator-fanen; højst 20 modeller). Tom = den valgte cloud-model |
| `ORCH_POOL_DOWN_MIN` | 30 | Minutter puljen springer en cloud-model over, efter den er fejlet |
| `ORCH_POOL_MIN_TPS` | 8 | Cloud-modeller, der er målt langsommere end dette (tokens/s), bruges sidst i puljen |

## Reviews

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_REVIEW_TESTS` | 1 | `0` slår test-review fra |
| `ORCH_REVIEW_REPORTS` | 0 | `1` gennemgår analyserapporterne i reverse engineering-projekter mod koden (til i nye reverse engineering-projekter, der må bruge skyen) |
| `ORCH_TEST_REVIEWER` | `deepseek` | Hvem der laver test- og rapport-review: `deepseek`, `claude`, `nvidia`, `gemini`, `opencode` eller `local` (Claude bruger dit abonnement og falder tilbage til DeepSeek, når den ikke svarer; en lokal model virker også med `--no-cloud`) |
| `ORCH_TEST_REVIEW_DEEPSEEK_MODEL` | | DeepSeek-modellen, når DeepSeek laver test-reviewet; tom = samme som planlæggerens DeepSeek-model |
| `ORCH_TEST_REVIEW_NVIDIA_MODEL` | `nvidia/nemotron-3.5-super-vl-120b-a12b` | Modellen, når NVIDIA laver test-reviewet |
| `ORCH_TEST_REVIEW_GEMINI_MODEL` | `gemini-3.8-flash` | Modellen, når Gemini laver test-reviewet |
| `ORCH_TEST_REVIEW_OPENCODE_MODEL` | `deepseek-v4.1-flash` | Modellen, når OpenCode Go laver test-reviewet |
| `ORCH_TEST_REVIEW_LOCAL_MODEL` | `qwen4-35b-64k:latest` | Ollama-modellen, når en lokal model laver test-reviewet |
| `ORCH_TEST_REVIEW_CLAUDE_MODEL` | `sonnet` | Claude-modellen, når Claude laver test-reviewet: `opus`, `sonnet` eller `haiku` |
| `ORCH_REVIEW_MILESTONE` | 1 | `0` slår milepæls-review fra |
| `ORCH_MILESTONE_REVIEWER` | | Hvem gennemgår en færdig milepæl: `provider` eller `provider:model` (fx `claude:opus`, `gemini:model`, `local:model`). Tom = DeepSeek. En valgt cloud-model bruges ikke med `--no-cloud`; en lokal model virker der |
| `ORCH_FAIL_REVIEWER` | | Hvem gennemgår en fejlet test og en worker, der går i ring: `provider`, `provider:model` eller `off`. Tom = DeepSeek. Ikke en lokal model; en valgt cloud-model bruges ikke med `--no-cloud` |
| `ORCH_FAIL_REVIEWS` | 3 | Reviews af fejlede tests pr. forsøg |
| `ORCH_LOOP_REVIEWS` | 2 | Reviews, når workeren går i ring, pr. forsøg |
| `ORCH_WORKER_SCORE` | `claude` | Hvem der giver worker-modellen karakter efter hver milepæl: `claude`, `deepseek`, `0` (fra) eller `provider` / `provider:model` (fx `claude:opus`, `local:qwen4-35b-64k`). Kan dommeren ikke svare, regnes karakteren ud fra de talte fakta. Med `--no-cloud` bruges kun en lokal model eller Claude |
| `ORCH_WORKER_LESSONS` | | `0` slår lærte regler fra: ingen forslag, og godkendte regler føjes ikke til workerens prompt i dette projekt |

## Snydevagt

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_GUARD_AUTO` | til | `0` slår fra, at snyd-vagten selv afgør klare sager; den spørger så dig hver gang |
| `ORCH_GUARD_JUDGE` | | Hvem der er dommer for en markeret ændring: `provider` eller `provider:model`. Tom = planlæggeren (Claude når planlæggeren er lokal). En lokal model giver kun et råd, og med `--no-cloud` bruges kun en lokal model eller Claude |

## Testbro og billedværktøj

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_BRIDGE_MAX_RUNS` | 20 | Testkørsler uden for sandkassen pr. forsøg |
| `ORCH_BRIDGE_WAIT_S` | 540 | Sekunder hjælpescriptet venter på en kørsel via broen |
| `ORCH_VISION_MODEL` | valget på Orchestrator-fanen | Vision-model til billedværktøjet. Tom = modellen valgt under **👁 Billeder og video** (Qwen4 35B som standard; Qwen 2.5 VL 7B er den lille) |
| `ORCH_VISION_MAX` | 15 | Filer pr. forsøg (billeder eller videoer) |
| `ORCH_VIDEO_FRAMES` | 8 | Enkeltbilleder, en video sendes som |

## Webside og beskeder

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_WEB` | 1 | `0` slår websiden fra |
| `ORCH_WEB_PORT` | 8765 | Port |
| `ORCH_WEB_HOST` | `0.0.0.0` | `127.0.0.1` skjuler siden for hjemmenetværket |
| `ORCH_WEB_URL` | findes selv | Adressen, der skrives i push-beskeder (findes normalt via Tailscale) |
| `ORCH_NTFY` | | ntfy-emne eller -adresse, i stedet for `notify.txt` |
| `ORCH_NOTIFY_HOURS` | 3 | Push, når en opgave har kørt så længe uden at bestå |

## Filer i orchestrator-mappen (ikke i git)

| Fil | Indhold |
|---|---|
| `web-token.txt` | Websidens hemmelige nøgle |
| `web-service.log` | Output fra den fælles webside (den kører uden vindue) |
| `notify.txt` | ntfy-emnet |
| `projects.json` | Projekter, der vises i projektvælgeren |
| `model-mem.json` | Målt hukommelsesforbrug pr. model (til GPU-estimatet) |
| `report.json` | Morgenrapport til/fra og tidspunkt |
| `worker-lessons.json` | Lærte regler pr. worker-model: godkendte, ventende og afviste, fælles for alle projekter |
| `vision-model.txt` | Billedmodellen valgt på Orchestrator-fanen, fælles for alle projekter |
| `crew.json` | Hver figurs egne tal på tværs af alle projekter: hvor mange gange den har været på arbejde, løste og fejlede opgaver, åbnede filer, søgninger, tokens, badges og den seneste opgave (kun for sjov) |
| `bench\` | Resultater, status, logs og midlertidige projekter fra [modeltesten](Model-Test-da) og hastighedstesten |
| `reverse-job.json` | Det seneste [reverse engineering](Reverse-Engineering-da)-job til websiden |
| `re-tools\` | Hentede værktøjer til [reverse engineering](Reverse-Engineering-da) |
| `re-uploads\` | Programmer sendt fra en anden enhed til [reverse engineering](Reverse-Engineering-da), indtil projektet har sin egen kopi; rester på over et døgn ryddes, næste gang du sender en fil |
