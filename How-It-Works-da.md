[English](How-It-Works)

# Sådan virker det

## Rollerne

- **Planlæggeren** – kender hele målet, men skriver ingen kode. Hvert kald starter fra filerne
  (målet, `HANDOVER.md`, `analyse.md`, git-loggen, tidligere forløb), så den løber aldrig tør for kontekst.
- **Workeren** – en kodeagent (dsh, Hermes eller Claude Code), der får én lille opgave med tom kontekst.
  Med dsh kan Claude Code tage over som eskalerings-worker efter gentagne fejl; Claude Code kan også vælges som worker til alle opgaver.
- **Orchestrator-scriptet** – kører testene, afgør bestået/fejlet, committer, vogter mod
  snyd, prøver igen og spørger dig.
- **Dig** – godkender milepæle og afgør, når noget ser mistænkeligt ud.

## Løkken

```mermaid
flowchart TD
    G[Goal file] --> P[Planner]
    P -->|one milestone, 2-8 tasks| A{You approve<br/>or correct}
    A -->|corrections| P
    A -->|yes| W[Worker, fresh context]
    W --> T[Orchestrator runs the test]
    T -->|fails| R[Retry with the failure,<br/>escalate or ask the planner]
    R --> W
    T -->|passes| V[Test review + cheat guard]
    V -->|ok| C[git commit]
    V -->|suspicious| J{Judge}
    J -->|clear| C
    J -->|send back| W
    J -->|in doubt| A2{You decide}
    A2 --> C
    C -->|next task| W
    C -->|milestone done| M[Milestone review,<br/>analyse.md + HANDOVER.md]
    M --> P
```

1. **Planlægning.** Planlæggeren foreslår **én milepæl ad gangen** med 2–8 små opgaver. Hver
   opgave har en prompt, de filer den må røre, en testkommando, et "færdig når" og en slags
   (`product` eller `repair`). Op til
   `ORCH_CLOUD_MAX` (4) af de sværeste opgaver mærkes ☁ til cloud-workeren. Fra `HANDOVER.md`
   og `analyse.md` læser den de nyeste milepæle, status og næste skridt, ikke kun filernes
   begyndelse. Ønsker om nye
   funktioner, du har sendt med knappen **💡 Ønske** eller kommandoen `ønske`, kommer med:
   planlæggeren planlægger opgaver til hvert ønske, eller siger, at der ikke var plads i denne
   milepæl, så det venter og kommer med i den næste (højst tre gange i træk), eller at det ikke
   kan lade sig gøre, så det bliver udsat med en begrundelse og en push. Planlagte ønsker skrives
   ind i målet.
   Dine stående instrukser kommer med ved hver planlægning: **🧭 Stående instrukser**
   under ⚙ › Kørsel på [websiden](Web-View), gemt i `<project>/.orch/USER_NOTE.txt`,
   og `"user_note"` i `plan.json` (begge tæller; en kopi af samme tekst bruges én gang).
   Efter to milepæle i træk, der mest reparerede tidligere arbejde, får planlæggeren besked om
   at flytte det samlede mål frem i den næste.
2. **Godkendelse.** Du svarer ja, stop eller skriver rettelser; planlæggeren planlægger igen med dem.
3. **Udførelse.** Hver opgave kører i en ny worker-session. Med dsh-workeren kan workeren sende en hjælper-subagent af sted med sin egen, tomme kontekst til at lede i mange filer; skal den ellers læse mere end ca. 8 filer, opgaven ikke nævner, eller en meget lang fil eller log, hvor den ikke ved, hvor svaret står, sender den først en hjælper og læser derefter kun de steder, hjælperen peger på. Har den selv læst 8 forskellige filer, opgaven ikke nævner, uden en hjælper, minder orchestratoren den én gang undervejs; påmindelsen varer et par trin, forsvinder hvis den bruger en hjælper, og bruges ikke i modeltesten. Filer, opgaven selv nævner, tæller ikke med. Den får også besked på ikke at læse en fil på over ca. 400 linjer fra en ende, men først søge med grep og så kun læse de linjer, den skal bruge. En hjælper kan kun læse og søge: den har read, grep og glob, men ingen shell og intet, der skriver. Live-proxyen fjerner de andre værktøjer fra dens forespørgsler, og et kald til et af dem erstattes med en besked om, at det blev blokeret, og logges. Dens kald vises i Log og Live med 🧩, og der kører højst én ad gangen lokalt (op til tre i skyen). Workerens egne subagenter kan slås til og fra under ⚙ og med en kontakt på Crew-fanen (kun med dsh-workeren); slået fra får workeren slet ikke værktøjerne, og reglen om dem er ikke i dens prompt. Spejderen har sin egen kontakt. Med `ORCH_SCOUT` slået til som standard (`ORCH_SCOUT=0` slår den fra) sender orchestratoren selv en hjælper ud før en stor opgave (opgavens filer fylder mindst 50 KB tekst), før workeren går i gang: den finder stederne, der skal rettes, og dens korte oversigt kommer med i workerens prompt. Den kan kun læse og søge, har 8 modelkald og en tidsgrænse, og fejler den, går workeren i gang uden. I skyen skal den svare efter 3 minutter og har 6 minutter i alt; med en lokal model skal den svare efter 2½ minut og har 10 minutter i alt. Spejderen kan slås til og fra under ⚙ og med en kontakt på Crew-fanen (kun med dsh-workeren). Oversigten gemmes til senere forsøg på samme opgave.
4. **Test.** Orchestratoren kører selv opgavens test. Workerens egne påstande tæller ikke.
5. **Review og vagt.** Nye eller ændrede tests bliver gennemgået, så snart de består, af
   DeepSeek, Claude, NVIDIA, Gemini eller en lokal model; [snyd-vagten](Safety-and-the-Cheat-Guard) tjekker
   diffen. Markerer den noget, afgør en dommer selv de klare sager: modellen, der er valgt til
   vagten, ellers planlæggeren (eller Claude når planlæggeren er lokal), og spørger dig om resten. Derefter `git commit`.
6. **Milepælens afslutning.** Hele milepælens diff bliver gennemgået (se nedenfor).
   Planlæggeren skriver milepælens afsnit i `analyse.md` og kun det ændrede i `HANDOVER.md`,
   med fundene, hele milepælens gate køres igen, og den spørger før næste milepæl.

### Milepæls-reviewet og commits lavet uden om orchestratoren

Orchestratoren committer kun sine egne opgave-commits (`<task id>: …`) og det afsluttende
dokumentations-commit. Commits, workeren selv laver, selvom den ikke må, findes ud fra dens
log og tæller som milepælens arbejde. Alle andre commits lavet, mens milepælen kørte – af dig,
af en anden session eller "Manuelle ændringer før orchestrator-opgave" – er ikke milepælens
arbejde:

- filer, som kun de commits har ændret, er udeladt af review-diffen;
- filer, de deler med milepælen, er markeret i diffen, så kun milepælens del gennemgås;
- revieweren får listen over de commits under "BRUGERENS EGNE COMMITS" og får at vide, at de
  er uden for scope: ingen fund om dem og intet råd om at rulle dem tilbage eller ændre dem.

Revieweren skal sige, hvornår et problem sker; uden et konkret scenarie tæller fundet kun som mindre. Efter diffen får den også de ændrede filer i fuld længde, så vidt der er plads.

Revieweren får også dine stående instrukser, og intet fund må gå imod dem. Dokumentationstrinnet
får også listen, så `HANDOVER.md` ikke tilskriver milepælen dine commits.

### Det afsluttende dokumentationstrin

- **Ét afsnit pr. milepæl.** Afsnittet (`## M34 – …`) erstatter et afsnit, som `analyse.md`
  allerede har for samme milepæl – ofte skrevet af milepælens egen dokumentationsopgave – i
  stedet for at blive føjet til. Ældre kopier fjernes, så en genkørsel af trinnet ikke giver
  dubletter. Planlæggeren ser det eksisterende afsnit og bliver bedt om at bevare dets fakta
  og ordlyden af dets nøgleord.
- **Kun det ændrede skrives.** Planlæggeren skriver ikke hele `HANDOVER.md`: den skriver
  milepælens afsnit (det erstatter det, der allerede står), generelle afsnit, der ikke længere
  passer (et afsnit, den har læst i sin helhed, og ikke et andet milepæls afsnit) og de næste
  skridt under `## Næste 3 skridt`, som ender sidst i filen. Andre milepæles afsnit,
  indledningen og afsnit, du selv har skrevet, bliver ord for ord. Den må aldrig omformulere
  tekst for at komme uden om en tests forbudte ord.
- **Hele gaten køres igen.** Milepælens gate bestod før dette trin, så testene fra alle dens
  færdige opgaver køres én gang til – dem, der skrev `analyse.md` eller `HANDOVER.md`, først,
  den sidste opgaves test (som regel den samlede gate med ældre milepæles regressions-gates)
  sidst – og der stoppes ved den første røde. En rød test køres én gang til, før den nye tekst
  får skylden; består den i andet forsøg, bliver den nye tekst stående, og loggen siger, at
  testen er ustabil, og at dokumentationen ikke er årsagen. Bryder den nye tekst gaten, lægges
  den gamle tekst tilbage så sparsomt som muligt: først kun `analyse.md`, så kun `HANDOVER.md`, så begge.
  Hvad der blev rullet tilbage, står i commit-beskeden (`Doc-gate: …`), i loggen og sendes som
  push. Er gaten rød også uden den nye tekst, beholdes den nye tekst, og det meldes.
  `ORCH_DOC_GATE=0` slår genkørslen fra.

## Når en opgave fejler

| Situation | Hvad sker der |
|---|---|
| Testen fejler | Workeren får et nyt forsøg med testoutputtet. Før det ser fejl-revieweren på fejlen og sender sit bud på årsagen med ([fejl-reviews](Cloud-Worker-and-Reviews#reviews-of-failed-tests)). DeepSeek gør det som standard. |
| Den lokale model har fejlet to gange | Cloud-workeren tager over (op til 2 forsøg) og bygger videre på de ucommittede ændringer. Se [Cloud-worker](Cloud-Worker-and-Reviews). |
| Fejler stadig | Planlæggeren afgør: prøv igen, del opgaven op, spring den over eller spørg dig. Når den spørger dig, forklarer den først med almindelige ord, hvorfor workeren er kørt fast, og anbefaler én vej frem; det ser du i spørgsmålet og i push-beskeden. Ucommittede ændringer fra en opgave, der opgives, gemmes med `git stash`. Når en opgave deles op, bliver nye noter (`.txt`, `.md`, `.csv`, `.log`), workeren har lagt i `findings/`, og som ikke er opgavens egne filer, committet og beholdt til de mindre opgaver. |
| Test-reviewet finder vigtige problemer | Testen reviewes, så snart den består, og workeren får fundene med det samme (testbroen afslutter med kode 4); opgaven sendes højst tilbage to gange: først med alle vigtige fund, og én gang mere med kun dem, der stadig ikke er løst; nye fund venter på milepæls-reviewet. |
| Testen består allerede uden opgavens ændringer (`ORCH_RED_TEST=1`) | Testen viser ikke, at opgaven virker; opgaven går tilbage til workeren én gang med outputtet. |
| Den lokale model fejler stadig, Claude Code er installeret | Med dsh-workeren kører næste forsøg efter `ORCH_CLAUDE_ESCALATE_AFTER` fejlede forsøg (standard 3) på Claude Code (`claude -p`, dit abonnement) i stedet. `0` slår det fra; indstillingen ligger under ⚙ (0, 2–5). |

Før et nyt forsøg starter, får det en overlevering fra det forrige forsøg, lavet ud fra dets log uden et modelkald: de filer, det rettede og læste (mest brugte først), dets sidste kommandoer, dets sidste ord og hvad der ligger ucommittet nu. Det får besked på at starte med de filer og ikke gentage en løsning, der allerede fejlede. Et forsøg, der blev afbrudt, tæller ikke, og en log fra før opgaven blev startet forfra, bruges ikke.

### Claude Code som eskalerings-worker

Når dsh-workeren har fejlet en opgave `ORCH_CLAUDE_ESCALATE_AFTER` gange (standard 3), og
`claude` ligger på PATH, kører næste forsøg på Claude Code i stedet for dsh. Den bruger modellen
fra Claude-planlæggerens indstilling (`ORCH_CLAUDE_MODEL`; tom = Claude Codes egen standard) og
dit abonnement, så der tælles ingen API-pris. Den kører uden sandkasse og kører selv opgavens
test, og den må ikke committe eller røre git-historikken; webhentning og websøgning er
slået fra. Værktøjskald vises i loggen som med dsh, og loglinjen er mærket 🟠 Claude
Code. Orchestratoren kører stadig testen og committer bagefter.

Sessionen gemmes: når den starter, viser loggen session-id'et (`🟠 Claude-session: <id> …`, skrives også til live-filen), så du bagefter kan åbne sessionen i projektmappen med `claude --resume <id>`.

Claude Code kører uden `ANTHROPIC_API_KEY` i miljøet, så den altid bruger dit Claude-abonnement og ikke API-kontoen – også når nøglen er sat til planlæggerens API-fallback.

### Claude Code som worker til alle opgaver

Vælg **🟠 Claude · Opus** eller **🟠 Claude · Haiku** i worker-knappen øverst, eller sæt
`--worker claude` (indstillinger: `worker = claude`, `ORCH_CLAUDE_WORKER_MODEL`; `opus` er
standard, og Opus får større opgaver end Haiku). Så løser Claude Code alle opgaver, og
planlæggeren får besked om det: hverken en lokal model eller cloud-workeren bruges. DeepSeek
bruges kun til reviews, hvis `DEEPSEEK_API_KEY` er sat, og reviews er slået til. Kørslen
bruger dit Claude-abonnement, så der tælles ingen API-pris i statistikken.

Den kører uden sandkasse og kører selv opgavens test, og den kan se billeder. Den starter
stadig hver opgave med tom kontekst, laver ingen web-opslag og må ikke committe eller røre
git-historikken. Loglinjen er mærket 🟠 med modellens navn, fx `🟠 claude-opus`.

- **Grænsen for abonnementet er nået:** kørslen venter, til grænsen åbner igen (det
  nulstillingstidspunkt Claude Code oplyser, eller en halv time hvis der ikke er noget), og
  kører så forsøget igen. En pause stopper kørslen, og vælger du en anden worker på websiden,
  fortsætter den med det samme. Forsøget tæller ikke som fejlet.
- **Claude er ikke logget ind:** kørslen beder dig logge ind med `claude auth login` i en
  terminal og derefter prøve igen. Forsøget tæller ikke som fejlet.

Har kørslen allerede ændret filer, da grænsen blev nået, får næste forsøg besked om at
fortsætte fra de ucommittede ændringer.

## Særtilfælde

- **Ustabile tests.** Fejlede en test tidligere i samme opgave og består den så, køres den én
  gang til. Fejler gentagelsen, tæller den som fejlet med "USTABIL TEST", så worker og
  planlægger ved, at den er tidsafhængig. `ORCH_TEST_RECHECK=always` kører igen efter
  hver bestået test, `never` slår det fra.
- **Ingen ændringer.** Består testen, men workeren har ikke ændret nogen filer (ud over `.orch`),
  bliver opgaven ikke committet af sig selv. Du vælger: prøv igen, godkend som færdig eller stop.
  Du kan også skrive en besked til workeren, som så prøver igen med den.
- **Infrastrukturfejl.** Fejler workeren med noget som "SERVER: 502", "Ollama
  not available", "Strata ikke tilgængelig" eller slet intet svar, og har den intet ændret,
  tæller forsøget ikke, og testen køres ikke. Er Ollama nede, venter orchestratoren (ét push)
  og prøver så igen – højst 3 gange pr. opgave. Kører workeren på Strata, og Strata ikke
  svarer, starter orchestratoren Strata igen og venter på samme måde.
- **Modellen kører i ring.** Live-proxyen advarer "⚠ modellen gentager sig", når de sidste
  400 tegn af et modelkald allerede er forekommet to gange i samme kald; orchestratoren advarer
  også, når workeren kalder det samme værktøj med præcis de samme argumenter 3 gange i træk,
  eller skifter frem og tilbage mellem de samme to kald i 3 runder.
  Hver giver ét push pr. forsøg. Når workeren gentager sig, sender vagten et fast tip ind i det
  kørende forsøg med det samme, og fejl-revieweren ser på de seneste trin og ændringerne indtil nu
  (DeepSeek som standard) og erstatter det med et konkret tip; højst `ORCH_LOOP_REVIEWS` (2) reviews pr. forsøg. Tippet
  og reviewet får orchestratorens eget resultat af den nyeste kørsel af testen uden for
  sandkassen – bestået, fejlet, i gang eller ikke kørt – og om filerne er ændret siden, så de
  ikke kalder en test bestået, når den fejlede. Et tip
  når kun modellen med en ny forespørgsel, så når et svar går i ring, afbryder live-proxyen
  det og sender igen med tippet i samme svar til workeren – højst to gange pr. modelkald, og
  ikke mens et værktøjskald er i gang. At vente igen og igen på et baggrundsjob (`job_output`,
  `wait_agent`) giver intet tip og stopper først workeren efter fem gange grænsen (40 kald i
  træk som standard) og kun, når den samme venten har varet mindst 30 minutter, hvis jobbet
  aldrig bliver færdigt; et kald, der venter på et job, tæller
  ikke med i en runde, og modeltesten får ingen hjælp. Tippet
  kommer med i workerens næste modelkald og forsvinder, når workeren kommer videre. Efter
  `ORCH_LOOP_ABORT` ens værktøjskald i træk – eller så mange runder med to kald, der skiftes –
  (standard 8; `0` slår det fra) stoppes workeren, forsøget tæller som fejlet, og næste forsøg
  får en note om, hvad workeren gik i ring om. Et
  review, der er på vej, får svare først, og tippet får 3 kald til at virke; det dobbelte af
  grænsen stopper altid. Stoppes forsøget alligevel, følger reviewet med til næste forsøg.
- **Tidsgrænsen nås.** En dsh-worker, der er ved at skrive sit svar eller en fil, når tiden er gået, får en tredjedel mere, mindst 10 minutter, én gang pr. forsøg. Stoppes forsøget alligevel, får næste forsøg besked om at fortsætte fra det, der allerede står i projektet, og planlæggeren får tallene: minutter, modelkald, tid brugt på at vente på modellens første ord, den største kontekstbrug og eventuel ekstra tid. Den får besked om ikke at skyde skylden på konteksten eller opgavens størrelse, når tallene ikke viser det.
- **Afbrudte forsøg.** Stopper orchestratoren midt i et forsøg (Ctrl+C, lukket vindue,
  dræbt proces), tæller det forsøg ikke, når du starter igen.
- **En forældet `RUN.json`.** `.orch/RUN.json` angiver den kørende orchestrators pid og
  starttid; supervisoren fjerner den, når kørslen slutter. Windows genbruger pid'er, så en fil,
  der er blevet liggende (fx efter en dræbt supervisor), kan pege på en helt anden proces.
  Websiden regner kun kørslen for levende – og **⛔ Nødstop** dræber den kun – når den proces
  er startet før tidspunktet i `RUN.json`, altså når det virkelig er orchestratoren.
- **Tekst i testkommandoen.** Testkommandoen er kode, men planlæggeren skriver nogle gange
  en forklaring ind i den (fx `python tests\test_x.py -> exit 0; findings/x.txt slutter med
  OK`). Før testen køres, beholder orchestratoren kun de rigtige kommandoer, gemmer den
  rensede kommando på opgaven og skriver en advarsel med det, der blev sprunget over. Ellers
  ville PowerShell køre hver enkelt del, og en filsti alene åbner filen i dens program (en
  `.txt`-fil i Notesblok), så testen altid fejler.
- **Snapshots.** Før hvert worker-forsøg gemmes arbejdsmappen som et commit under
  `refs/orch/<task>/<attempt>` (uden at røre HEAD), så et fejlet forsøg kan undersøges
  eller gendannes. Slås fra med `ORCH_SNAPSHOT=0`.

## Ny kode uden genstart

`run` starter selve orchestratoren som en underproces. Mellem opgaverne (og før en ny
milepæl planlægges) tjekker den, om `orchestrator.py`, `liveproxy.py`, `strata_server.py`, `worker_score.py`, `worker_lessons.py`,
`orch_common.py`, `scout.py`, `image_looks.py`, `report_review.py` eller orchestratorens `tests/check_report.py` er ændret. Er de det,
og kan den nye kode kompilere, gemmer den sin tilstand og genstarter på den nye kode ("↻ Ny
orchestrator-kode fundet"). Den kørende opgave gøres altid færdig først; ny kode med en
syntaksfejl ignoreres (med én advarsel). Samme mekanisme bruges til indstillinger gemt på
[websiden](Web-View#settings).

`webview.py` genindlæser sig selv inde i den kørende server, og åbne sider genindlæser sig selv, når
siden ændrer sig.
