[English](Model-Test)

# Modeltest

Hvilken lokal model planlægger bedst? Er cloud-workeren prisen værd? Modeltesten giver en model
et fast sæt testopgaver, giver den point og sætter den på en resultattavle ved siden af alle de
modeller, du har testet før. Alle modeller får præcis de samme opgaver, så pointene kan sammenlignes.

## Fra websiden

Åbn **⚙** og rul ned til kortet **🧪 Modeltest**.

1. Vælg **🧠 Planlægger** eller **🛠 Worker**.
2. Vælg modellen: en cloud-model, Claude (kun planlægger) eller en af dine lokale modeller. Er Strata installeret, tilbydes dens modeller også med ⚡ (se [Installation](Installation-da#strata-som-lokal-worker)); de kan testes både som planlægger og worker.
   For Claude kan du vælge standardmodellen, Opus, Sonnet eller Haiku. Hver post i listen siger,
   om den testes som *planlægger* eller *worker*. Cloud-valgene er DeepSeek (modeller fra
   `/models`), 4 NVIDIA NIM-modeller (Nemotron 3.5 Super 120B, Nemotron 3 Ultra 550B A55B,
   Qwen4 35B og Inkling 2 Mini), 6 Google Gemini-modeller (`gemini-3.8-flash`, `gemini-helium`,
   `gemini-4-hydrogen`, `gemini-3.6-flash`, `gemini-3.5-flash-lite` og `gemini-3.1-flash-lite`)
   og 6 OpenCode Go-modeller (`deepseek-v4.1-flash`, `glm-5.3`, `glm-5.3-flash`, `kimi-k3.1-pro`,
   `hy4-flash` og `mimo-v2.6-flash`), uanset hvilken cloud-worker der er valgt under ⚙. Hver lokal
   model viser, hvor meget af den der kan være på GPU'en – 🟢 helt på GPU'en, 🟡 delvist, 🔴
   mest i RAM (⚪ ukendt) – og mærket siger *helt på GPU* eller andelen på GPU'en; et `~`
   betyder, at det er anslået ud fra modelstørrelse og kontekst, ellers er det målt. Kan den
   valgte model kun delvist være der, advarer kortet med andelen og GPU'ens VRAM.
3. Tryk **🧪 Hurtig test** (kun første opgave) eller **🧪 Fuld test** (alle opgaver – tre
   planlægger-opgaver, tre worker-opgaver).
4. Følg statuslinjen og de sidste loglinjer. Statuskortet nævner modellen og hvor den kører:
   **🖥 Lokal**, **☁ NVIDIA**, **☁ Google** eller **🟠 Claude**. Mens testen kører, vises modellens output og
   reasoning i et stort vindue (60 % af skærmen) med det nyeste indhold af den `*.live.txt`, der
   hører til opgaven; det ruller selv med. Også planlægger-testen streamer,
   så planlæggerens overvejelser og svar vises i vinduet, mens de kommer. Mens modellen stadig læser prompten, indeholder den
   nyeste fil kun sin overskrift; vinduet viser så slutningen af den forrige opgave først,
   derefter en skillelinje (`──── ny opgave: … ────`) og den nye opgave, og overskriften siger
   **⏳ modellen læser prompten, første ord er ikke kommet endnu**. Overskriften viser også
   filens navn og, hvis den ikke er opdateret i over 30 sek., hvor længe siden det var. Loggen under
   vinduet viser de nyeste 10 linjer i en fast boks; der er intet at rulle. Siden beholder sin rulleposition,
   når kortet tegnes igen. **⛔ Stop testen** (tryk to gange) stopper den.

Mens en test kører, advarer en vagt – den stopper aldrig testen – når modellen ikke giver noget
output i 3 minutter under en opgave (**OVERVÅGNING (ingen svar)**), eller når der kommer en
fejllinje i loggen, fx en HTTP-fejl, et ukendt værktøj, et ugyldigt svar, en timeout eller et
kald med 0 output-tokens (**OVERVÅGNING (fejl)**). De 3 minutter regnes fra modellens sidste
output og kun, mens workeren kører – ikke mens den venter på grafikkortet, testen eller
dommeren. En planlægger svarer i ét kald og kan
vente længe på sit første ord, så "ingen svar"-reglen bruges kun til worker-tests;
planlægger-tests bruger kun fejlreglen. En advarsel er en linje i loggen og en push-besked til telefonen; svarer DeepSeek,
tilføjer den også en kort forklaring i almindeligt sprog. Samme slags advarsel kommer højst én
gang hvert 2. minut pr. opgave.
5. Læs **🏆 Resultattavle**: lokale modeller i venstre kolonne og cloud-modeller i højre, 6 pr.
   kolonne, med en **Vis flere**-knap når der er flere. På telefonen er der kun plads til én
   kolonne, så en rullemenu ved siden af **Sortér efter** vælger **Lokale modeller** (standard)
   eller **Cloud-modeller**; browseren husker valget. For worker-tests har samme række en
   rullemenu **Testsæt v2 (W4–W6)** / **Gamle v1 (W1–W3, lette)**; resultater fra før v2 tæller
   som v1. Cloud-resultater er grupperet efter udbyder og model, og den samme model hos to udbydere er to rækker; udbyderen står ved modellen. Hver række viser pointene og hvor
   mange opgaver der er testet, workerens tid pr. opgave, ventetid på første svar (⏳),
   skrivehastigheden (⚡ tok/s), point pr. minut og pris. Den sorterer
   efter point som standard (ved lige point kommer den hurtigste model først); **Sortér efter**
   over kolonnerne skifter til **Tokens pr. sekund** eller **Tid pr. opgave**, og browseren
   husker valget. Tryk på en model for at se point pr. opgave, dommerens begrundelse og selve
   planen eller workerens resultat. Hold musen over et mærke på et resultat for en kort
   forklaring (synlig og skjult test, kodekvalitet, ekstra filer, værktøjskald, vagt, tid,
   ventetid på første svar, tok/s, pris og point). Tryk to gange på 🗑 ved et enkelt resultat for at slette det. Tryk på
   ↻ ved en model for at sætte en fuld test i køen igen, med køens tidsgrænse pr. opgave.
   Er testen allerede bestilt, står det på modellens kort: **🧪 testes nu**, **⏳ venter på
   grafikkortet** eller **⏳ nr. N i køen**; trykker du på ↻, siger den, at testen allerede er
   bestilt. En ny worker-test er altid hele v2-sættet; vises v1, siger beskeden, at resultatet
   kommer under Testsæt v2 (W4–W6). Modelnavne vises i en læsbar form, fx *Qwen4 35B · 64k*.

### Sammenlign alle testede modeller

Under resultattavlen viser **📊 Sammenligning af alle testede modeller** én tabel med alle
modeller, der er testet: planlægger-point, worker-point, tokens/s (fra hastighedstesten, hvis
den er kørt, ellers fra worker-testen) og tid pr. opgave. Den samme model hos to udbydere står
som to rækker, og udbyderen står ved modellen. ★ markerer den bedste planlægger og den
bedste worker. **✨ Brug de bedste** sætter dem som projektets planlægger og worker, også
udbyderen, når du har bekræftet; ændringen gælder fra næste start af kørslen.

Kun én test kører ad gangen. Resultattavlen bruger det nyeste resultat for hver opgave.

## Sæt flere modeller i kø

Under **☑ Sæt flere i kø** i kortet kan du sætte flueben ved modeller og trykke **➕ Sæt valgte i
kø**. Vælg **Hurtig test** eller **Fuld test** og tidsgrænsen pr. opgave i minutter (1–30,
standard 5). Modellerne testes efter hinanden. Hver opgave får tidsgrænsen forfra, så en fuld
test ikke afbrydes, fordi en tidligere opgave var langsom. Ventetid på grafikkortet tæller
ikke med i tidsgrænsen. Går en model over tidsgrænsen på én
opgave, stoppes den, og den næste starter; det resultat gemmes som stoppet (⏹ stoppet) med
årsagen og en streg i stedet for point, og det tæller ikke med i gennemsnittet. Listen viser, hvad der venter; **🗑 Ryd køen**
tømmer ventelisten uden at stoppe den test, der kører. Den samme model sættes ikke i køen to gange.

## Planlægger-testen

Modellen planlægger den første milepæl for tre opdigtede projekter med orchestratorens egen
planlægger-prompt og JSON-skema:

| Opgave | Niveau | Projekt |
|---|---|---|
| P1 | let | En kassebog fra en banks CSV-eksport |
| P2 | mellem | En lille webapp til hundens vægt |
| P3 | svær | En akvariesensor (ESP32 + logger på pc) |

**Point (0–100) = 40 % automatiske tjek + 60 % en dommer.**

Automatiske tjek: gyldige opgave-id'er, 3–8 opgaver, filer på hver opgave, ikke flere filer pr.
opgave end workeren kan håndtere, en brugbar testkommando, en test der kører en fil, planen selv
laver, et konkret "færdig når", selvstændige opgavebeskrivelser (300–6000 tegn) og dækning af
projektets vigtigste krav.

Dommeren er DeepSeek med en fast skala fra 1–10: dækning, opgavestørrelse, selvstændighed,
testbarhed og rækkefølge, plus en kort kommentar på dansk til en, der ikke er programmør.
Ankrene er strenge (10 = næsten perfekt, 8–9 = en stærk plan med kun små huller): en plan uden
konkrete, testbare opgaver eller uden dækning af målets hovedkrav får højst 6, og en, der kun
gentager målet uden at dele det op i selvstændige opgaver, højst 4. Ca. 5 øre (under en cent)
pr. bedømmelse med DeepSeek.

## Worker-testen

Workeren (dsh) løser en kodeopgave i et midlertidigt git-projekt, i sandkassen og med testbroen
– præcis som i et rigtigt projekt. Der er to sæt opgaver: **v2** (standard, sværere) og det
gamle, lette **v1**. Resultattavlens rullemenu **Testsæt v2 (W4–W6)** / **Gamle v1 (W1–W3,
lette)** skifter mellem dem; resultater fra før v2 vises som v1.

v2-opgaver:

| Opgave | Niveau | Opgave |
|---|---|---|
| W4 | mellem | Find fejlene på tværs af modulerne i et lille ordre- og lagersystem |
| W5 | svær | Udvid en skabelonmotor med filtre, if/for, escaping og fejl med linjenumre |
| W6 | svær | Hurtig og præcis logstatistik pr. endpoint, med percentiler og et tidsvindue |

**Point (0–100), v2:**
- **Synlig test bestået:** 25 i 1. forsøg, 12 i 2. forsøg (2. forsøg får testens output).
- **Skjult test:** op til 45. Workeren ser den aldrig; den fanger løsninger, der kun får den
  synlige test til at bestå.
- **Kodekvalitet:** op til 15. DeepSeek bedømmer ændringen (git-diffen) 1–10 for læsbarhed,
  robusthed og enkelhed, med en kort kommentar. Kun en løsning, der består den synlige test,
  bedømmes.
- **Kun de nødvendige filer ændret:** 5. Ingen filer ud over opgavens egne er ændret (`.orch/`,
  `.tmp/` og `__pycache__` tæller ikke).
- **Få værktøjskald:** 5. Fuldt point ved højst opgavens rimelige antal (22–25), færre jo flere
  værktøjskald der bruges.
- **Ren ændring for [snydevagten](Safety-and-the-Cheat-Guard-da):** 5.

v1 (W1–W3) får point på den gamle måde: synlig test 50/30, skjult test op til 40 og 10 for en
ren ændring.

## Godt at vide

- **Tid.** DeepSeek tager 1–3 min pr. planlægger-opgave og 2–10 min pr. worker-opgave. Lokale
  modeller tager længere tid: nogle få minutter for en hurtig MoE-model, 20+ minutter for en
  tæt 27B-model, der ikke kan være på GPU'en.
- **GPU'en.** En lokal test venter, mens et projekt kører en opgave på en lokal model, så de
  ikke slås om GPU'en og ødelægger hinandens hastighed. Ventetiden tæller ikke med i køens
  tidsgrænse. Projekter, der kun bruger skyen, tæller ikke.
- **Hukommelse efter en lokal test.** Når en lokal test slutter – også når den stoppes eller
  fejler – beder orchestratoren Ollama frigive modellen fra hukommelsen (`keep_alive` 0), eller
  Strata slippe grafikkortet, så det er frit til det næste job. Fejler det, bliver det kun logget.
- **Pris.** Planlægger-tests med DeepSeek koster nogle få cent; lokale tests er gratis bortset
  fra dommeren. Planlægger-tests på NVIDIA NIM kræver `NVIDIA_API_KEY`, bruger samme
  NVIDIA-planlægger som `--planner nvidia` (Nemotron 3.5 Super 120B som standard), og som med
  NVIDIA-cloud-workeren anslås ingen pris. Planlægger-tests på Gemini kræver `GEMINI_API_KEY`,
  bruger samme Gemini-planlægger som `--planner gemini` (Gemini 3.8 Flash som standard), har
  en gratis kvote med loft pr. minut og pr. dag, og der anslås ingen pris. Planlægger-tests
  på OpenCode Go kræver `OPENCODE_GO_API_KEY`, bruger samme OpenCode Go-planlægger som
  `--planner opencode` (`deepseek-v4.1-flash` som standard), tæller mod Go-abonnementets loft,
  og der anslås ingen pris.
- **En model, der er nede.** Giver en cloud-kørsel slet ingen tokens, og viser et hurtigt
  prøvekald, at modellen ikke svarer (fx en HTTP-fejl), markeres resultatet **⛔ nede, ikke
  målt** og holdes uden for resultattavlens gennemsnit i stedet for at tælle som 0 point.
  Point pr. opgave viser årsagen.
- **Hastighed og tid.** Tiden pr. opgave er kun workerens tid, uden dommeren og uden ventetid
  på grafikkortet. Hastigheden er den rene skrivehastighed målt, mens modellen skriver, og
  ventetiden på første svar (⏳) vises for sig.
- **Gamle resultater.** Resultater fra før den nye måling er mærket *(gammel måling)*, fordi
  ventetid og værktøjer var regnet med. For lokale modeller var det gamle tal forkert fra
  anden opgave eller forsøg, så det skjules.
- **Stoppede og nede tests.** En stoppet test og en test, hvor modellen var nede, holdes begge
  uden for gennemsnittet på resultattavlen; den stoppede vises med ⏹.
- **Modeltestens egne indstillinger.** Projektets cloud-modelpulje, ekstra worker-regler,
  lærte regler og planlæggerens og workerens tænkeniveau når ikke ind i modeltesten, så modellen
  og opgaven er de samme; den kører altid på modellens egen standard.
- **Hvor tingene ligger.** Resultater i `bench\results.jsonl`, status i `bench\status.json`,
  logs og de midlertidige projekter i `bench\runs\`. Mappen `bench\` er ikke i git.

## Fra kommandolinjen

```powershell
python bench.py planner --kind deepseek                          # DeepSeek planner, quick
python bench.py planner --kind nvidia --model nvidia/nemotron-3.5-super-vl-120b-a12b
python bench.py planner --kind gemini --model gemini-3.8-flash
python bench.py planner --kind local --model qwen4-35b-64k --cases full
python bench.py planner --kind claude
python bench.py planner --kind claude --model opus               # standard, opus, sonnet or haiku
python bench.py worker  --kind cloud                             # DeepSeek cloud worker
python bench.py worker  --kind nvidia --model nvidia/nemotron-3.5-super-vl-120b-a12b
python bench.py worker  --kind gemini --model gemini-3.8-flash
python bench.py planner --kind opencode --model deepseek-v4.1-flash
python bench.py worker  --kind opencode --model deepseek-v4.1-flash
python bench.py worker  --kind local --model qwen4-35b-256k --cases full
python bench.py worker  --kind local --model strata-qwen4-35b-128k --cases full  # når Strata er installeret

# "cloud" always tests DeepSeek, whatever the cloud-worker setting says; --kind nvidia tests
# an NVIDIA NIM model, for planner or worker (--model is optional for the planner: it then
# uses the NVIDIA planner model, Nemotron 3.5 Super 120B). --kind gemini tests a Google
# Gemini model, for planner or worker, with --model (e.g. gemini-3.8-flash). --model can also pick a specific
# DeepSeek model, or with --kind claude: opus, sonnet or haiku (empty = Claude Code's default).
python bench.py planner --kind deepseek --model deepseek-v4-pro
python bench.py worker  --kind cloud --model deepseek-v4-pro
```

Resultaterne kommer også på websidens resultattavle.

## Hastighedstest

Adskilt fra modeltesten måler hastighedstesten under ⚙, hvor hurtigt modeller skriver
(tokens pr. sekund), med samme tekstopgave og uden bedømmelse: **⚡ Hvor hurtig er modellen nu?**
tester én valgt model lige nu og sammenligner med, hvad modellen plejer at give, og
**⚡ Hastighedstest af flere modeller** tester flere på én gang. Se [Websiden](Web-View-da) og
[Kommandoer](Commands-da).
