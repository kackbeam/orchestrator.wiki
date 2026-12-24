[English](Cloud-Worker-and-Reviews)

# Cloud-worker og reviews

De fleste opgaver kan køre på en lokal model. De sværeste – og reviews – går til et cloud-API.
Med Claude Code som worker til alle opgaver (`--worker claude`) er cloud-workeren slået fra:
milepæls- og fejl-reviewene bruger DeepSeek som standard (hvis `DEEPSEEK_API_KEY` er sat, og
reviews er slået til), worker-karakteren bruger Claude og vagten planlæggeren, og hver
opgave kan få en model for sig; test-reviewet kan i stedet bruge Claude, NVIDIA, Gemini
eller en lokal model.

## Cloud-udbyder

Cloud-workeren taler et OpenAI-kompatibelt API. DeepSeek er standard; cloud-workeren kan i
stedet køre på NVIDIA NIM (`https://integrate.api.nvidia.com/v1`, nøgle i `NVIDIA_API_KEY`),
valgt med `ORCH_CLOUD_PROVIDER=nvidia`, på Google Gemini
(`https://generativelanguage.googleapis.com/v1beta/openai`, nøgle i `GEMINI_API_KEY`),
valgt med `ORCH_CLOUD_PROVIDER=gemini`, eller på OpenCode Go
(`https://opencode.ai/inference/go/openai/v1`, nøgle i `OPENCODE_GO_API_KEY`), valgt med
`ORCH_CLOUD_PROVIDER=opencode`, alle også under ⚙ på websiden. Geminis gratis kvote
tillader få kald pr. minut: ved minutgrænsen venter kaldet, så længe Google beder om (højst
3 pauser pr. kald), og er dagens kvote brugt op, går cloud-workeren og test-reviewet videre
til DeepSeek. Milepæls- og fejl-reviews bliver på DeepSeek som standard (en anden model kan
vælges til hver); test-reviewet kan bruge Claude, NVIDIA,
Gemini, OpenCode Go eller en lokal model (se [Test-review](#test-review)). Planlæggeren kan også køre på
NVIDIA NIM (`--planner nvidia`), Gemini (`--planner gemini`) eller OpenCode Go
(`--planner opencode`); en OpenCode Go-planlægger lader DeepSeek planlægge, mens Go-loftet er
nået. En ukendt udbyder
kræver eksplicit `ORCH_CLOUD_BASE_URL` og `ORCH_CLOUD_API_KEY_ENV`.

| Variabel | Standard | Betydning |
|---|---|---|
| `ORCH_CLOUD_PROVIDER` | `deepseek` | Cloud-workerens API: `deepseek`, `nvidia` (NVIDIA NIM), `gemini` (Google Gemini) eller `opencode` (OpenCode Go) |
| `ORCH_CLOUD_BASE_URL` | efter udbyder | API'ets basis-URL (uden `/` til sidst) |
| `ORCH_CLOUD_API_KEY` | | Nøglen direkte, i stedet for miljøvariablen |
| `ORCH_CLOUD_API_KEY_ENV` | efter udbyder | Variablen med nøglen (`DEEPSEEK_API_KEY` / `NVIDIA_API_KEY` / `GEMINI_API_KEY` / `OPENCODE_GO_API_KEY`) |
| `ORCH_NO_FALLBACK` | | `1`: intet automatisk skift fra NVIDIA, Gemini eller OpenCode Go til DeepSeek, når de er nede, Geminis dagskvote er brugt op eller Go-loftet er nået, ingen OpenCode Go-planlægger falder tilbage til DeepSeek, og en opgave bliver på en cloud-model, der er for langsom |
| `ORCH_SLOW_WAIT_S` | 60 | En cloud-model, der venter mindst så mange sekunder med sit første output fire kald i træk, flytter opgaven til en anden model. `0` = aldrig |
| `ORCH_STALL_S` | 300 | Et cloud-kald, der ikke har givet noget nyt i så mange sekunder, stoppes og spørges igen af live-proxyen; sker det to gange i træk, flyttes opgaven til en anden model. `0` = aldrig |
| `ORCH_CLOUD_MODEL` | `deepseek-flash` (DeepSeek) / `nvidia/nemotron-3.5-super-vl-120b-a12b` (NVIDIA) / `gemini-3.8-flash` (Gemini) / `deepseek-v4.1-flash` (OpenCode Go) | Cloud-workerens model |
| `ORCH_CLOUD_MAX_TOKENS` | 131072 (DeepSeek) / 65536 | Højst antal output-tokens pr. kald. Cloud-workeren får højst 65.536 af dem, så dsh beholder mere af konteksten til opgaven; sætter du selv variablen, gælder den også for workeren |

Værdier, der kun findes i Windows' brugermiljø, læses fra registreringsdatabasen og kopieres ind
i miljøet, så dsh-processen også får nøglen. En DeepSeek-nøgle skal starte med `sk-`. Gemte
modelnavne fra en anden udbyder (fx `deepseek-flash` eller `gemini-helium`) ignoreres efter
skift: kørslen skriver en advarsel i loggen og bruger udbyderens standardmodel – vælg den nye
model under ⚙; for NVIDIA tilbyder siden 9 modeller: GLM 5.3 Flash
(`z-ai/glm-5.3-flash`), Nemotron 3.5 Super 120B (`nvidia/nemotron-3.5-super-vl-120b-a12b`;
standard), Nemotron 3 Ultra 550B A55B (`nvidia/nemotron-3-ultra-550b-a55b`),
`poolside/laguna-xs-2.1`, `moonshotai/kimi-k3.1-pro`, `qwen/qwen4-35b-a3b`,
`stepfun-ai/step-5-preview`, `thinkingmachines/inkling-2-mini` og
`thinkingmachines/inkling-2-small`. For Gemini tilbyder den 6 modeller med Gemini 3.8 Flash
(`gemini-3.8-flash`) som standard: `gemini-helium`, `gemini-4-hydrogen`, `gemini-3.6-flash`,
`gemini-3.5-flash-lite` og `gemini-3.1-flash-lite`. For OpenCode Go tilbyder den 6
modeller med `deepseek-v4.1-flash` som standard: `glm-5.3`, `glm-5.3-flash`,
`kimi-k3.1-pro`, `hy4-flash` og `mimo-v2.6-flash`. `python
orchestrator.py doctor` skriver udbyderen, dens basis-URL og om nøglen er sat.

### Automatisk skift til DeepSeek

Er cloud-workeren sat til NVIDIA, Gemini eller OpenCode Go, og afviser udbyderen et prøvekald
(fx en DEGRADED-funktion, Geminis dagskvote er brugt op, eller Go-loftet er nået), eller
kommer to forsøg i træk ikke i gang, skifter cloud-workeren til DeepSeek resten af kørslen og
sender en push-besked. De gemte indstillinger ændres ikke. `ORCH_NO_FALLBACK=1` slår det fra.
En OpenCode Go-planlægger lader også DeepSeek planlægge, mens Go-loftet er nået.

### Cloud-modelpulje

Under **Cloud-modelpulje** på Orchestrator-fanen kan du lægge cloud-modeller (NVIDIA NIM,
Google Gemini, OpenCode Go og DeepSeek) i en pulje. For hvert cloud-forsøg vælger orchestratoren den bedste brugbare model
i den: modeller, der ikke er nede, først, efter deres point fra modeltesten afrundet til
nærmeste 5 (nyeste resultat pr. opgave, fra v2 hvis modellen har nogen, uden stoppede eller
nede tests), og en langsom model sidst. Ved lige point vinder en model uden ekstra pris
(NVIDIA, Gemini eller OpenCode Go) over betalt DeepSeek; en model, der ikke er testet, står lavest. En model, der fejler (eller
fejler et prøvekald), springes over i 30 min. (`ORCH_POOL_DOWN_MIN`), og en model, der er
målt langsommere end 8 tokens/s (`ORCH_POOL_MIN_TPS`), tæller som langsom. Skift til en
anden model laver en ny proxy og patch, som det automatiske skift også gør. En tom pulje,
eller en hvor alle modeller er nede, giver den gamle adfærd: den valgte cloud-model.

Listen viser hver models test-point, hastighed og tilstand – **klar**, **langsom** eller
**nede** – og lader dig flytte, fjerne eller tilføje modeller (højst 20). Tilstanden gemmes
i `.orch/cloud_health.json`.

### En cloud-model, der er for langsom

Lader en cloud-model workeren vente mindst `ORCH_SLOW_WAIT_S` (60) sekunder på det første
output fire kald i træk, flyttes opgaven til en anden model. Forsøget tæller ikke med.
Rækkefølgen er en anden gratis model fra cloud-modelpuljen, så en lokal model (lokal Strata
ved kun sky, ellers den lokale worker-model), så en betalt model fra puljen og først til
sidst DeepSeek. `ORCH_NO_FALLBACK=1` beholder opgaven på den langsomme model, og er
dagsbudgettet brugt op, bruges ingen betalt model. En langsom model springes over i puljen i
`ORCH_POOL_DOWN_MIN` (30) minutter, og når opgaven rykker til en lokal model, starter nye
cloud-opgaver på den lokale model i samme tid. En opgave flyttes højst 3 gange.
`ORCH_SLOW_WAIT_S=0` slår det fra. Er der ingen anden model, skriver kørslen det i loggen
og sender én push-besked.

### Et cloud-kald, der går i stå midt i

Når et cloud-kald ikke har givet noget nyt i `ORCH_STALL_S` (300) sekunder, stopper live-proxyen
det. Er svaret allerede helt, men blev streamen ikke lukket, slutter det normalt. Ellers spørger
den igen i samme svar til workeren, når det er sikkert – der er ikke sendt halve værktøjskald
eller halve hændelser til workeren; ellers får workeren en fejl og prøver selv igen. Tiden
regnes fra det sidste nye ord, så livstegnskommentarer fra serveren nulstiller den ikke. Et
svar, der slutter, nulstiller tællingen. Sker det to gange i træk, flyttes opgaven til en anden
model som ved en for langsom cloud-model. `ORCH_STALL_S=0` slår det fra; en lokal model
overvåges aldrig sådan.

### En cloud-model, hvis kvote er brugt op

Svarer en cloud-opgaves model med en HTTP 429-kvotefejl (i dsh's slutbesked eller `dsh: QUOTA:`
i dens output), er modellens kvote brugt op. OpenCode Gos brugsloft (`UsageLimitError`) og et
afsluttet abonnement (`EntitlementError`) tæller på samme måde. Forsøget tæller ikke, og opgaven går videre til en
anden model: først en anden model fra cloud-modelpuljen (den brugte model markeres som nede og
springes over der), ellers DeepSeek. Loggen siger *kvoten er brugt op: forsøget tæller ikke, og
opgaven går videre på en anden model*. En opgave flyttes højst 3 gange, og
`ORCH_NO_FALLBACK=1` beholder den på modellen. Har workeren allerede ændret filer, får næste
forsøg besked om at fortsætte fra de ucommittede ændringer. En push-besked siger, hvilken
model der løb tør for kvote, og hvad den skiftede til, eller at der ikke var en anden model at
skifte til; den vises også i bunden af websiden.

## Cloud-worker

To slags opgaver kører på cloud-modellen (DeepSeek `deepseek-flash` som standard, med
tænkning), i samme dsh-sandkasse og med de samme regler som lokale opgaver:

- **☁-opgaver.** Planlæggeren markerer højst `ORCH_CLOUD_MAX` (4) opgaver pr. milepæl som de
  sværeste eller vigtigste. De vises med ☁, når du godkender milepælen; skriv fx "M5.T2 lokalt"
  som rettelse for at ændre det.
- **Eskalering.** Når den lokale model har fejlet en opgave to gange, tager DeepSeek over (højst
  2 forsøg) og bygger videre på de ucommittede ændringer. Uafhængigt af det kan Claude Code tage
  over som worker efter gentagne fejl (standard 3) – se [Sådan virker det](How-It-Works-da).

Projektets kode sendes til cloud-udbyderen i de opgaver. Nøglen er worker-udbyderens egen
([ovenfor](#cloud-udbyder)). Din egen dsh-opsætning ændres ikke – orchestratoren skriver sin egen
`.orch\logs\dsh-cloud.patch.yml`. Live-visningen virker også for cloud-opgaver.

| Indstilling | Betydning |
|---|---|
| `--no-cloud` | Alt lokalt; ingen cloud-worker, ingen reviews. |
| `--cloud-only` / `ORCH_CLOUD_ONLY=1` | Alle opgaver på cloud-workeren; workeren bruger ikke den lokale model, alle opgaver er ☁, ingen eskalering. Kan cloud-workeren ikke starte (fx ingen nøgle), stopper den i stedet for at falde tilbage. |
| `ORCH_CLOUD_MAX` | ☁-opgaver pr. milepæl (standard 4). |
| `ORCH_WORKER_EFFORT` | Hvor meget workeren tænker: `off`, `low`, `medium`, `high`, `max` (⚙ → Worker-tænkning). Virker også med cloud-modellerne; en model uden niveauet bruger sit nærmeste, og afviser udbyderen det, bruger cloud-workeren sin egen standard. Et lavere niveau gælder ikke svære opgaver, der sendes videre til skyen eller Claude. Tom = modellens egen standard. Det gamle navn `ORCH_CLOUD_EFFORT` virker stadig |
| `ORCH_CLOUD_MODEL` | En anden model (fx `deepseek-v4-pro`, dyrere). |
| `ORCH_CLOUD_CONTEXT_K` | Den kontekst dsh planlægger efter (standard 256k; modellen kan mere, grænsen holder prisen nede). |

Alle disse kan også sættes under ⚙ på [websiden](Web-View-da). Sky-knappen øverst på ⚙
vælger også, hvornår skyen bruges (kun sky, ved fejl eller fra), og hvilken cloud-model.

## Reviews

Når cloud-workeren er slået til, reviewer DeepSeek også. Det er almindelige API-kald – et review
kan ikke ændre noget i projektet. Test-reviewet kan i stedet bruge Claude, NVIDIA, Gemini eller en
lokal model, og en lokal model virker også med `--no-cloud`.

Hver review-opgave kan få en model for sig: test- og rapport-reviewet, milepæls-reviewet,
fejl-reviewet (som også hjælper en worker, der går i ring), worker-karakteren og vagtens
dommer. Klik på dens linje til venstre i toppen på en bred skærm, eller vælg under ⚙ →
Kontrol. Et valg er `provider` eller `provider:model`: `deepseek`, `claude` (med `opus`,
`sonnet` eller `haiku`), `nvidia`, `gemini`, `opencode` eller `local` (med en Ollama-model). Uden et
valg er alt som før. Et valg gemmes med det samme og bruges fra næste opgave; en linje, hvis
reviewer er ændret siden, viser det kommende valg i ravfarvet med →. Med `--no-cloud` bruges
kun en lokal model, bortset fra at Claude stadig må give worker-karakteren og være dommer for
vagten, som når intet er valgt. Fejl-revieweren kan ikke være lokal: den kører, mens workeren
arbejder, og workerens model har grafikkortet. Svarer en valgt model ikke, tager DeepSeek
reviewet, undtagen når den valgte model er lokal; worker-karakteren regnes så ud, hvis ingen
dommer svarer, og vagten spørger planlæggeren og så Claude. En lokal dommer for vagten giver
kun et råd.

### Test-review
Skriver eller ændrer en opgave en test (testkommandoens script, eller `test_*`, `selftest_*`,
`check_*`, `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`, `*_test.go` eller en klasse som
`FooTest.cs`), reviewes testen, så snart den består, mens workeren stadig er på opgaven:
tester den virkelig "færdig når"? Kan den bestå, mens koden ikke virker? Er den ustabil? Er der
rester af diagnose? Et fund skal sige, hvornår fejlen sker – hvilket input, hvilken tilstand eller ændring, og hvad der så går galt; uden det tæller det kun som mindre. Vigtige fund om programmet går direkte til workeren i samme session
(testbroen afslutter så med kode 4), så den kan rette testen og køre igen. Ved opgavens
slutning sendes opgaven højst tilbage to gange: først med alle de vigtige fund, og én gang
mere med kun de fund, der stadig ikke er løst efter workerens rettelse; nye fund venter så på
milepæls-reviewet. Fund om, hvordan dokumentation testes, noteres kun. Reviewet får brugerens
beskeder til workeren at vide. Slås fra med `ORCH_REVIEW_TESTS=0`.

DeepSeek laver det som standard. `ORCH_TEST_REVIEW_DEEPSEEK_MODEL` vælger en anden DeepSeek-model
til test-reviewet; tom = planlæggerens DeepSeek-model. Under ⚙ → Kontrol, eller med
`ORCH_TEST_REVIEWER`, vælger du
`claude`, `nvidia`, `gemini`, `opencode` eller `local` i stedet (`nvidia`, `gemini` og
`opencode` falder tilbage til DeepSeek, når de er nede, Geminis dagskvote er brugt op eller
Go-loftet er nået, med mindre `ORCH_NO_FALLBACK` er sat; `claude` kører kun på dit Claude-abonnement, med `opus`, `sonnet` eller `haiku` fra
`ORCH_TEST_REVIEW_CLAUDE_MODEL` (standard `sonnet`), og falder tilbage til DeepSeek, når Claude
ikke svarer; det er slået fra med `--no-cloud`; `local` virker også med `--no-cloud`). Kører workeren på Strata, svarer Strata også på det
lokale test-review, mens den har grafikkortet. Ventetiden på reviewet tæller ikke med i workerens
tidsgrænse.

### Rapport-review
I et reverse engineering-projekt, hvis program analyseres som kildekode, bliver analyserapporterne også gennemgået, når `ORCH_REVIEW_REPORTS=1`. Projektets `tests/check_report.py` beviser kun, at et citeret stykke kode findes, ikke at forklaringen er rigtig: her sendes rapporten og de metoder, den nævner, til den samme reviewer som test-reviewet, som tjekker, om en sætning modsiger den viste kode, er uden støtte i den, eller udelader et punkt, opgaven beder om. Kun filer under `work/source` sendes. En rapport uden kode at sammenligne med sendes ikke, og højst 3 rapporter pr. opgave gennemgås. Et program, der analyseres som maskinkode, har ingen kildekode at holde rapporterne op imod, så reviewet springes over, og kørslen siger det ved start.

Vigtige fund går direkte til workeren i samme session (testbroen afslutter med kode 4), og opgaven sendes højst tilbage én gang. Workeren må stå fast på en sætning i rapporten: viser koden, at rapporten har ret, lader den sætningen stå og skriver hvorfor i RESULTAT. Et fund, hvis citerede kode ikke findes i det, der blev sendt, noteres kun. Fra som standard; et nyt reverse engineering-projekt, der må bruge skyen, slår det til (`review_reports` i dets indstillinger), og **Brug kun den lokale model** holder det fra.

### Milepæls-review
Når milepælens sidste opgave består, reviewes hele milepælens diff af DeepSeek som standard, eller af den valgte milepæls-reviewer (`ORCH_MILESTONE_REVIEWER`); svarer den ikke, tager DeepSeek over, undtagen når den valgte model er lokal. Reviewereren skal sige, hvornår et fund sker; uden et konkret scenarie tæller det kun som mindre. Efter diffen får den de ændrede filer i fuld længde, så vidt der er plads, så den kan tjekke et fund mod koden omkring. Fundene vises før "planlæg
næste?", gemmes i `.orch\logs\review-M<n>.md`, kommer med i dokumentationen, og de vigtige går
til planlæggeren, så næste milepæl starter med at rette dem. Fund i produktkoden kommer først
("ret disse først"). Fund, der kun handler om tests, rapporter eller dokumentation, sendes med
for sig: planlæggeren må lave højst én opgave til dem alle sammen, i en milepæl der flytter
det samlede mål frem, og aldrig en milepæl kun for dem – de må ikke holde den fra at sætte
målet som færdigt. Slås fra med `ORCH_REVIEW_MILESTONE=0`.

### Reviews af fejlede tests
Når en test fejler – en, workeren bad om via [testbroen](Sandbox-Test-Bridge-and-Image-Tool-da),
eller orchestratorens egen kørsel – ser fejl-revieweren på opgaven, outputtet og ændringerne indtil nu
(DeepSeek som standard, `ORCH_FAIL_REVIEWER`; en lokal model kan ikke vælges, og svarer den valgte model ikke, tager DeepSeek over),
og sender sit gæt på årsagen og næste skridt tilbage til workeren sammen med resultatet. Højst
`ORCH_FAIL_REVIEWS` (3) pr. forsøg; samme fejl med samme ændringer reviewes kun én gang.
Fejl-reviewet får brugerens beskeder til workeren at vide.

### Reviews, når workeren går i ring
Når workeren kalder det samme værktøj med de samme argumenter 3 gange i træk, eller skifter
frem og tilbage mellem de samme to kald i 3 runder (eller live-proxyen ser den samme tekst
igen), ser fejl-revieweren på opgaven, de seneste trin og
ændringerne indtil nu (DeepSeek som standard, `ORCH_FAIL_REVIEWER`) og sender en konkret vej frem ind i det kørende forsøg. Det får
resultatet af den nyeste kørsel af testen uden for sandkassen, som orchestratoren selv så den
– bestået, fejlet, i gang eller ikke kørt, og om filerne er ændret siden – og det faste tip
siger det samme, så ingen af dem kalder en test bestået, når den fejlede. Før svaret er
klar, får workeren et fast tip med det samme. Et svar, der selv går i ring, afbryder
live-proxyen og sender igen med tippet i samme svar til workeren (højst to gange pr.
modelkald, og ikke mens et værktøjskald er i gang); det nye forsøg venter højst et minut på
reviewets tip og bruger ellers det faste. Næste forsøg på opgaven får at vide, hvad workeren
gik i ring om. Højst `ORCH_LOOP_REVIEWS` (2) pr. forsøg; modeltesten får aldrig denne hjælp.

### Worker-karakter
Efter hver milepæl får de worker-modeller, der arbejdede i den, et kort review og en karakter
fra 1 til 10, gemt på milepælen i `plan.json` og vist på Plan-fanen, i spørgsmålet når
milepælen er færdig, og i workerlisten under ⚙. Dommeren får de talte
fakta, hele workerens opsummering, udskriften fra fejlede tests og milepæls-reviewets vigtige
fund, og får at vide, når ingen har reviewet arbejdet: så betyder manglende fund ingenting, og
9 eller 10 gives kun for reviewet arbejde. Claude bedømmer som standard og bruger lidt af dit Claude-abonnement; en anden model kan
vælges med `ORCH_WORKER_SCORE` som `provider` eller `provider:model` (fx `claude:opus`,
`deepseek:model`, `nvidia:model`, `local:model`), og med `ORCH_WORKER_SCORE=deepseek`, eller
når Claude ikke kan svare, bedømmer DeepSeek. En valgt lokal model er den eneste dommer.
Giver ingen dommer et brugbart svar, regnes karakteren ud fra fakta: opgaver, forsøg, fejlede
tests, gentagne værktøjskald og værktøjsfejl. Et projekt, der kun kører lokalt, sender intet
til skyen og får den beregnede karakter, medmindre en lokal dommer er valgt.
`ORCH_WORKER_SCORE=0` slår det fra.

Mens projektet kører, bliver karakterer givet udefra i `.orch/logs/worker_scores.json` – en
liste af `{"title", "score"}` – gemt på de færdige milepæle, der endnu ikke har en karakter,
og filen fjernes bagefter.

Modellens gennemsnit på tværs af alle projekter vises i worker-listerne (⭐ gennemsnit og antal
milepæle). Fanen **⭐ Reviews** viser hvert review på tværs af alle projekter, nyeste først; tryk
på en model for kun at se dens reviews, og filtrer efter projekt eller karakterer under 6. Karakterer er på tre skalaer – fra en dommer med et review, fra en dommer uden og
regnet ud – og kun den bedste slags, en model har, tæller; en karakter uden review står med
*· ingen review af arbejdet*. Under ⚙ viser kortet **modeller i praksis** hver models
⭐-karakter og en liste, der kan foldes ud, med karakteren og reviewet pr. milepæl.

### Lærte regler

Den bedste kilde er test-reviewet; i reverse engineering-projekter tæller rapport-reviewet med på samme måde. Når det bliver ved med at sende modellens opgaver tilbage
for den samme slags fejl – mindst tre opgaver fra to milepæle, på tværs af dine projekter –
sorterer en dommer fundene i generelle slags fejl og foreslår en kort regel mod den mest
udbredte slags. En regel mod fejl i rapporter starter med "I rapporter:". En regel må skærpe en af workerens faste regler (citeret ord for ord), men
aldrig lempe en; en regel, der nævner en fil, et navn, en milepæl eller et af projektets egne
udtryk, eller bruger et eksempel fra et projekt, afvises. En regel kan begrænses til opgaver om
reverse engineering eller firmware. En opgave tæller også som sendt tilbage, når workeren fik fundene, mens den stadig
var på opgaven, og rettede dem. Ellers kan en dommer foreslå en kort regel, når den samme slags
svaghed går igen i worker-modellens review i mindst to milepæle. Dommeren er Claude eller
DeepSeek, som for worker-karakteren. Kan ingen dommer svare, spørges der igen efter næste
milepæl.

Forslaget venter under **🎓 Lærte regler** på Orchestrator-fanen; et mærke
på fanen og spørgsmålet, når en milepæl er færdig (og dets push-besked), siger, hvor mange der
venter. Du godkender det med **✔ Brug**, retter det eller afviser det med **✕ Afvis**; en afvist
regel foreslås ikke igen, og du kan stadig vælge **↩ Brug alligevel**. En godkendt regel føjes
til workerens prompt fra næste forsøg, for den model i alle projekter. En regel fra
test-reviewene viser, hvor mange opgaver der blev sendt tilbage før og efter den blev godkendt
(en opgave, der var i gang da, tæller på ingen af siderne); den anden slags viser modellens
gennemsnitskarakter før og efter, kun blandt milepæle af samme slags (med eller uden review).
Kontekststørrelsen i en lokal models navn betyder
ikke noget (`qwen4-35b-64k` og `qwen4-35b-128k` deler regler), og det gør placeringen heller ikke
(Ollama, Strata eller skyen); en model får aldrig en anden models regler. Knappen **Kun reverse
eng.** begrænser en regel til opgaver om reverse engineering eller firmware, og **Til alle
opgaver** lader den gælde alle opgaver igen. Højst 8 godkendte regler pr. model og 3, der venter. Det kræver test-review
eller karakter til workeren; `ORCH_WORKER_LESSONS=0` (eller ⚙ → Kontrol) slår forslag fra og
holder op med at bruge reglerne i dette projekt. Modeltesten bruger dem aldrig.

Reglerne gemmes i `worker-lessons.json` i orchestrator-mappen (ikke i git).

## Pris

Grove tal med `deepseek-flash`:

| Hvad | Typisk pris |
|---|---|
| Planlægningskald | under en cent |
| Review | ca. en cent |
| Rapport-review (reverse engineering) | 1–3 cent |
| Review af fejlet test | ca. en halv cent |
| Cloud-opgave | nogle få cent |
| En hel milepæl, alt i skyen | $0,20 – $1 |

Efter hvert cloud-kald skriver orchestratoren tokens og en anslået pris (for DeepSeek ud fra
dens prisside, inklusive billigere timer uden for spidsbelastning). For NVIDIA står der
*gratis*, for OpenCode Go *på Go-abonnementet* (kaldene tæller mod loftet pr. 5 timer, uge og
måned), og for Gemini eller en anden udbyder *pris ukendt*, og totalen i loggen tæller kun
DeepSeek (se API'ets egen forbrugsside; med en Gemini-nøgle i et
projekt med betaling tager Google penge for kaldene, og kun dens forbrugsside ved det), og
`ORCH_CLOUD_PRICES` gælder ikke. Overstyr
eller tilføj DeepSeek-priser med `ORCH_CLOUD_PRICES`, et JSON-objekt som
`{"flash": [cache hit, cache miss, output]}` i USD pr. 1M tokens; modelnavnet matches på en
delstreng, med `flash` og `pro` som reserve. Alt logges i `.orch\logs\cloud-usage.jsonl`;
websidens ⚙-fane viser forbrug pr. dag, måned, milepæl, opgave og projekt (alle registrerede
projekter) og, med DeepSeek, kontoens saldo.

Forbigående DeepSeek-fejl (429, 5xx, netværk) prøves igen med stigende ventetid, højst
`ORCH_DEEPSEEK_RETRIES` (4) gange; en forkert nøgle (401) eller en forkert forespørgsel (400)
fejler med det samme.

## Dagsbudget

Under **⚙** eller på Orchestrator-fanen kan du sætte **Dagsbudget for DeepSeek ($)**. Når dagens forbrug når det, kører
resten af dagen lokalt: ingen ☁-opgaver, ingen eskalering, ingen reviews og ingen forklaring
til info-ruderne fra en DeepSeek-planlægger. Med Claude Code
som worker stopper kun reviews resten af døgnet; Claude arbejder videre. I kun-sky-tilstand
stopper kørslen i stedet ("kør den igen i morgen, eller hæv budgettet"). Du får én push-besked
om dagen, når budgettet er nået. Lad feltet være tomt for ingen grænse. Budgettet tæller
forbruget i skyen fra alle registrerede projekter, også dem i andre mapper.
