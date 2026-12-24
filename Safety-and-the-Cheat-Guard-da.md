[English](Safety-and-the-Cheat-Guard)

# Sikkerhed og snydevagten

Kodeagenter under pres "løser" nogle gange en opgave ved at svække testen, lave en mock af den
svære del eller efterlade et midlertidigt hack. Orchestratoren er bygget, så det ikke slipper
igennem ubemærket.

## Testen kører uden for modellen

Workeren kan ikke selv erklære en opgave bestået. Orchestratoren kører opgavens testkommando
selv, uden for workerens session, og kun en bestået kørsel derfra tæller. Nye eller ændrede
tests bliver også [reviewet](Cloud-Worker-and-Reviews-da) af den valgte model: DeepSeek,
Claude, NVIDIA, Gemini, OpenCode Go eller en lokal.

## Snydevagten

Efter en bestået test, før commit, gennemgår orchestratoren ændringerne. Ser noget mistænkeligt
ud, læser en dommer det. Dommeren er modellen, der er valgt til vagten, ellers planlæggeren,
eller Claude når planlæggeren er lokal; en lokal dommer kan kun anbefale. Er dommeren sikker, bliver ændringen committet eller sendt
tilbage til workeren uden at vente på dig. Orchestratoren stopper stadig og spørger dig, hvis:

- **en testfil er ændret, slettet eller omdøbt** uden at stå i opgavens filer. En test, der
  omdøbes til noget, der ikke er en test, tæller som slettet. En testfil, som
  opgaven selv nævner, og som slettes, markeres også, så dommeren kan godkende den; står den
  ikke i opgavens filer, bliver du spurgt. Testfiler er testkommandoens script, `test_*`,
  `selftest_*`, `check_*`, `tests/`, `__tests__/`, `*.test.*`, `*.spec.*`, `*_test.go`,
  `*_spec.rb` og klassenavne som `FooTest.cs` (men ikke `latest.cs` eller `contest.py`).
  (Rapporter i `findings/`, fx `findings/test_build.txt`, er ikke testfiler.)
- **en test er slået fra eller tjekker intet:** fx `pytest.skip`, `xfail`, `@unittest.skip`,
  `skipTest`, `it.skip`, `xit`, `@Disabled`, `t.Skip()`, `[Fact(Skip = …)]`, `assert True`,
  `assertTrue(true)` eller `expect(true)`. Et skip med en betingelse (`skipif`, `skipUnless`) er
  almindeligt. Et testscript, der havde et tjek før og ikke har noget tilbage, markeres også,
  selv når det er omdøbt.
- **en ny linje ligner et midlertidigt hack:** `TEMP DIAG`, `DEBUG-MIDLERTIDIG`, `mock`, `fake`,
  `MemReg`, "midlertidig" sammen med ord som diagnose, debug, hack, fix, kode, patch, eller
  engelske former som `temporary debug`, `tmp_debug` eller `temp fix`. `mock` og `fake` fanges
  også inde i navne, fx `use_mock`, `fake_data` eller `MockSensor`. Markdown-filer, `.orch`,
  meget lange minificerede linjer og vendinger som "ingen mocks" ignoreres.

`mock` og `fake` er tilladt i unit-test-mapper (`src/test/`, `src/androidTest/`, `__tests__/`,
`*.test.js/.ts`, `*.spec.*`), hvor testdubletter er normale. Det gælder ikke testkommandoens
egne scripts, og `TEMP DIAG` m.fl. fanges overalt.

### Vagten og de klare sager

En dommer læser hver ændring, vagten markerer: modellen, der er valgt til vagten, ellers den
valgte planlægger, eller Claude når planlæggeren er lokal. Er den sikker, bliver ændringen committet eller sendt tilbage til
workeren uden at vente på dig. Du bliver stadig spurgt ved tvivl, ved et stop, når en
tilbagesendelse ikke har nogen besked til workeren, når dommeren vil committe en ændring, hvor
en test uden for opgavens filer er slettet eller en test er slået fra, eller en ændring for
stor til, at den så det hele, og når den vil sende opgaven tilbage, efter at vagten selv har
gjort det to gange. En lokal
dommer kan kun anbefale. Afgørelsen står i loggen og i opgavens detaljer på websiden. Slås
fra under ⚙ → Kontrol (`ORCH_GUARD_AUTO=0`); så spørger vagten dig hver gang. I et nyt
reverse engineering-projekt lavet med **Brug kun den lokale model** starter den slået fra.

### Dit svar

| Tast | Betydning |
|---|---|
| `c` | Commit alligevel |
| `r` | Send tilbage til workeren med en forklaring |
| `q` | Stop; ændringerne forbliver ucommittede (`git diff --cached` viser dem) |
| `a` | Bed en dommer om en analyse (planlæggeren, eller Claude når planlæggeren er lokal eller ikke kan nås) |
| hvilken som helst tekst | Din egen besked til workeren |

Med **`a`** læser en dommer opgaven, vagtens fund og hele ændringen og anbefaler commit, sende
 tilbage eller stop med en kort begrundelse. Dommeren er modellen, der er valgt til vagten,
ellers den valgte planlægger, eller Claude når planlæggeren er lokal; en lokal dommer kan kun anbefale. Spørgsmålet kommer tilbage
med anbefalingen, mærket med dommeren; du bestemmer stadig. Foreslår den at sende tilbage,
sender `m` analysens besked til workeren. Claude prøves via den valgte Claude-model
(`ORCH_CLAUDE_MODEL`) og Claude Code (dit Claude-abonnement; log ind én gang med `claude`
→ `/login`) eller ellers `ANTHROPIC_API_KEY`. Claude Code startes uden nøglen, så den bruger
abonnementet.

På [websiden](Web-View-da) er de samme valg knapper, med diffen et tryk væk.

## Andre tjek

- **Ingen ændringer, men testen består** → committes ikke af sig selv; du bliver spurgt. Du kan
  skrive en besked til workeren, som så prøver igen med den.
- **Ustabil test** → køres igen efter en bestået kørsel, der fulgte efter en fejl; fejler
  gentagelsen, tæller det som fejlet.
- **Rød test** (med `ORCH_RED_TEST=1`) → når en opgave tilføjer eller ændrer testfiler, køres
  testen på projektet, som det var før opgavens ændringer, med de nye testfiler kopieret ind.
  Består den allerede der, tester den ikke opgaven, og opgaven går én gang tilbage til workeren
  med det output. Slået fra som standard.
- **Snapshot pr. forsøg.** Før hvert worker-forsøg gemmes arbejdskopien (også usporede filer,
  der ikke ignoreres) som en commit under `refs/orch/<task>/<attempt>`, så et fejlet forsøg kan
  undersøges eller gendannes. HEAD og branchen røres ikke. Slås fra med `ORCH_SNAPSHOT=0`.
- **Infrastrukturfejl** tæller ikke som forsøg, så en nedbrudt modelserver ikke kan brænde
  forsøgene af.
- **Dit eget ucommittede arbejde ved start** committes først ("Manuelle ændringer før
  orchestrator-opgave") og bliver den nye basis for en ventende opgave, så snydevagten og
  reviews ikke markerer de godkendte ændringer igen.
- **Commits lavet uden om orchestratoren**, mens en opgave kører (af dig eller en anden
  session), er ikke workerens arbejde. Snydevagten og test-reviewet sammenligner de stagede
  ændringer med HEAD, ikke med den commit, opgaven startede fra, og sådanne commits nævnes i
  loggen ("ℹ … lavet uden om orkestratoren"), så du kan se dem. Den diff, dommeren i vagten
  ser, udelader også filer, de commits har ændret. Commits, workeren selv laver, selvom den
  ikke må, findes ud fra dens log (hashen i gits svar eller commit-beskeden), nævnes i loggen
  med ⚠ og tjekkes også af vagten og test-reviewet.

## Sandkasse

dsh-workeren kører med `--permission-mode workspace-write --approval-policy never`: den kan
rette i projektet, men kører i en sandkasse (fx afvises skrivning i registreringsdatabasen, og
programmer med vinduer og browsere kan ikke starte). Den eneste vej ud er
[testbroen](Sandbox-Test-Bridge-and-Image-Tool-da), som kører præcis planlæggerens
testkommando – intet, workeren selv vælger.

Claude Code som worker (ved eskalering eller valgt til alle opgaver) startes uden sandkasse og
må selv køre opgavens test og se billeder. Den får
besked på ikke at committe eller røre git-historikken (commit, push, reset, rebase og checkout
er ikke tilladt), og hentning og søgning på nettet er slået fra. Orchestratoren kører stadig
testen og committer bagefter.

Workerens regler forbyder også mocks og nødløsninger, der kun er lavet for at bestå en test.

**Workeren må ikke stoppe dine programmer.** En shell-kommando, der stopper programmer efter navn
(`Stop-Process -Name`, `taskkill /IM`, `pkill`, `killall` …), når aldrig workerens harness:
live-proxyen erstatter den med en besked om, at kommandoen blev blokeret, og loggen siger
🛡 blokeret. At slå processer op (fx `Get-Process chrome`) er stadig tilladt. Workeren får
besked på kun at stoppe programmer, den selv har startet i forsøget, og kun med deres
proces-id; som Claude Code-worker er kommandoerne efter navn ikke tilladt.

Med `ORCH_TEST_ALLOW` sat (fx `python,node`) afvises en test, der starter et andet program –
både orchestratorens egen testkørsel og testbroen. Tom = alle programmer tilladt.

## Craft Anything til workeren

Når [Craft Anything](https://github.com/storytold/craft-anything) er installeret, og
`ORCH_CRAFT_ANYTHING=1`, kan workeren (dsh eller Claude, ikke Hermes) få 13 af dets
læseværktøjer til færdige programmer. En MCP-server kører uden for workerens sandkasse, så
`craft_proxy.py` lader kun de værktøjer slippe igennem, og kun for filer i projektmappen.
Værktøjerne lægger ca. 4.300 tokens til hvert modelkald. Fra som standard; til i nye reverse
engineering-projekter, men ikke for Amiga-programmer, som det ikke kan læse. Skift det under
**Craft Anything til workeren** på Orchestrator-fanen (`ORCH_CRAFT_ANYTHING`).

## Projektets filer er data

Planlæggeren, reviewerne, reviewet af fejlede tests og dommeren i vagten får besked på at
behandle projektets filer og testoutput som data, ikke som instruktioner. Kun din feedback og
systemprompten er instruktioner. En besked fra dig til workeren har en kode, som kun
orchestratoren kender, så tekst i en fil ikke kan udgive sig for at være en.

## Hemmeligheder

- `web-token.txt`, `notify.txt`, `projects.json` og alt under `.orch/logs/`, `settings.json`,
  `push.json`, `RUN.json` og `QUESTION.json` holdes uden for git.
- Push-beskeder indeholder kun projektnavn, opgave-id og en kort årsag.
- Websiden kræver den hemmelige nøgle; se [Websiden](Web-View-da).
- API-nøgler gives ikke videre til tests eller til Claude som worker, så de ikke havner i en
  log ved et uheld; `ORCH_TEST_KEYS` lader projektets tests få navngivne nøgler alligevel.
  Det stopper ikke ondsindet kode: nøglerne ligger stadig i dit Windows-brugermiljø.

## Sky betyder deling

I cloud-opgaver og reviews sendes projektets kode til cloud-API'et: den valgte reviewer til
hver opgave (DeepSeek som standard til test-, milepæls- og fejl-reviews; Claude til
worker-karakteren og planlæggeren til vagten, medmindre en anden model er valgt; i
reverse engineering-projekter, hvor rapport-reviewet er slået til, sender det også rapporten
og de metoder, den nævner), den valgte planlægger (DeepSeek som standard, NVIDIA NIM med
`--planner nvidia`, Google Gemini med `--planner gemini`, eller OpenCode Go med
`--planner opencode`) og den valgte cloud-worker
(DeepSeek, NVIDIA NIM med `ORCH_CLOUD_PROVIDER=nvidia`, Google Gemini med
`ORCH_CLOUD_PROVIDER=gemini`, OpenCode Go med `ORCH_CLOUD_PROVIDER=opencode`, eller en model
fra cloud-modelpuljen). På Geminis gratis kvote
må Google bruge indholdet til at forbedre deres produkter. Når snyd-vagten markerer en
ændring, læser dens dommer også ændringen: den valgte dommer til vagten, ellers planlæggeren, eller Claude når planlæggeren er
lokal. Med `--no-cloud` bruges kun en lokal model, undtagen Claude til worker-karakteren og vagten. Brug `--no-cloud`
(eller "Kun lokalt" i websidens indstillinger), hvis koden ikke må forlade maskinen, og slå
**Vagten afgør klare sager selv** fra under ⚙ → Kontrol (`ORCH_GUARD_AUTO=0`), når planlæggeren
er lokal. I et
[reverse engineering](Reverse-Engineering-da)-projekt går den oversatte kildekode også til
skyen, medmindre **Brug kun den lokale model** er sat, da projektet bliver lavet.
