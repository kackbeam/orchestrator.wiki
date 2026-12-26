[English](Web-View)

# Websiden

`run` starter en lille webserver (port 8765), så du kan følge og styre orchestratoren fra
telefonen. Der er også en fælles side, der kører hele tiden og viser alle projekter.
Brugerfladen er på dansk. Den er bygget til telefonen først, men virker også på en stor skærm.

| Hjem | Plan | Live | Indstillinger |
|---|---|---|---|
| ![Hjem](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-home.png) | ![Plan](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-plan.png) | ![Live](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-live.png) | ![Indstillinger](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-settings.png) |

## Første besøg og adgang

- Ved start skriver `run` links med en hemmelig nøgle (`?k=…`). Åbn et af dem **én gang** på
  telefonen; browseren husker så nøglen i en cookie, og adressen uden nøgle virker.
- Vælg "Føj til startskærm" i browserens menu for at få et app-ikon. I den installerede app passer siden til den skærm, Android viser, så knapperne i bunden bliver synlige.
- Nøglen ligger i `web-token.txt` i orchestrator-mappen. Slet filen for at lave en ny
  (telefonen skal så have det nye link).
- Uden nøglen får du kun "Ingen adgang". Ændringer (svar, pause, indstillinger) kræver også
  cookien og en særlig header i forespørgslen.
- Væk hjemmefra: brug [Tailscale](Remote-Access-with-Tailscale-da). Åbn aldrig porten i din router.

## Topkortet: modellens status

Øverst på computeren og i **Hjem** på telefonen:

- **🧠 PLANLÆGGER** – mens planlæggeren arbejder, står en stor knap øverst på alle faner med, hvad den laver, og hvor længe, fx **PLANLÆGGER · Planlægning af næste milepæl · ⏱ 1:05**; tryk på den for at åbne Plan-fanen, hvor dens output vises live. Reviews har deres egne reviewere og viser ikke knappen.
- **Fasen** – læser prompten, tænker, skriver, kalder et værktøj eller kører et værktøj – med
  modelkaldets nummer, antal værktøjskald og et ur, der tikker. Mens en subagent arbejder, står
  figurens navn i fasen, som i loggen.
- **Hvad den laver** – workerens seneste værktøjskald med samme mærke og farver som rækkerne
  i Live: filen og hvor mange linjer der er lagt til eller fjernet, eller kommandoen. En venten på `wait_agent` vises som ⏳ venter og står som *Holder pause og venter*, fordi workeren også bruger den til en almindelig pause. Er workerens nyeste skridt en venten (`wait_agent`, `job_output` eller en pause), siger kortet i stedet, hvad den venter på: *Venter på sin subagent* eller *Venter på et baggrundsjob*; en venten, der er slut, bliver ikke stående, mens modellen tænker. Mens workeren venter på en test, den har bestilt via [testbroen](Sandbox-Test-Bridge-and-Image-Tool-da), siger kortet også det: den venter på testresultatet eller på reviewet af testen. En lang
  kommando skæres af med "…" i stedet for at løbe ud af kortet. Det vises
  på tværs af faser, når der er et værktøjskald i den aktuelle tur. Ellers står der i almindelige
  ord, hvad workeren laver, fx *Læser projektinformation*, *Retter kode*,
  *Dokumenterer fund*, *Beder om en testkørsel*, *Bygger firmware med ESPHome*, *Kører en
  kommando*, *Venter på et baggrundsjob*. Et opslag i Ghidra står som *Slår op i Ghidra*, og
  læsning af REA's overblik som *Læser REA's overblik*. Hold musen over for at se opgaven og det
  rå værktøjskald.
- **🟠 Claude arbejder** – når Claude Code er worker (valgt til alle opgaver eller ved
  eskalering), kører den uden om live-proxyen. Statuskortet læser da det seneste skridt fra
  loggen og viser, hvad Claude laver, og hvor længe siden det var, fx *Retter kode · 2 min.
  siden sidste skridt*.
- **Et sjovt ord** ved siden af: *drejer på potentiometeret*, *finder gaffatapen frem*,
  *spoler kassettebåndet tilbage* … Det skifter med få sekunders mellemrum.
- **En ventebjælke**, når workeren venter på et værktøj med en tidsgrænse (`job_output` med en
  timeout, `Start-Sleep`, …): en bjælke fyldes ved siden af et ur, fx **⏳ 3:12 / 10:00 · venter
  højst 10 min**. Den bliver orange, hvis tiden løber ud. Bliver jobbet færdigt tidligt, går
  workeren videre, og bjælken forsvinder. Den regnes ud fra modelkaldets egne tider, så den
  passer, også hvis du åbner siden midt i ventetiden.
- **Fem ringe** i højre side af kortet: workerens kontekst, grafikkortets belastning, dets
  hukommelse **VRAM**, systemets **RAM** og grafikkortets **TEMP**. Hver ring fyldes som en
  måler: den fyldte del går grøn → gul → rød langs ringen; TEMP-ringen er fuld ved 100 °C. På
  telefonen vises tre ringe: workerens kontekst (**WORKER**), planlæggerens kontekst i dens
  seneste kald (**PLANNER**) og **VRAM**; RAM, belastning og temperatur er skjult. Planlæggerens tal viser, hvor meget af sin kontekst
  planlæggeren brugte i det seneste kald (hvert kald starter tomt); det gemmes i
  `.orch/logs/planner-context.json` for alle fire planlæggere, og reviews tæller ikke med.
  Hver ring viser tallet i midten (procent,
  eller °C for TEMP) og tones ud, når der ikke er tal (kontekstringen, når ingen model kører).
  Hold musen over en ring for kontekstens brugte tokens af det hele og tokens/s, kortets navn,
  brugt VRAM af det hele, temperatur og watt, eller brugt RAM af det hele – inklusive hvor meget
  af den indlæste model der ikke kunne være i VRAM.
- **En smal opdelt statuslinje** for milepælen. Mens en test kører uden for sandkassen –
  workeren der beder om det via [testbroen](Sandbox-Test-Bridge-and-Image-Tool-da), eller
  orchestratorens egen test, når workeren er færdig – viser toppen af statuskortet **🧪 Tester**
  med et ur, der tæller fra anmodningen (fx **🧪 Tester · ⏱ 2:05**); testens navn står, når
  musen er over. Aktivitetslinjen siger **Kører opgavens test**, eller **Workeren venter på
  testen**, når workeren bestilte testen og stadig venter på den – også mens den kalder
  `job_output` eller `wait_agent` imens. Det aktive stykke af statuslinjen bliver ravfarvet og
  stribet. Efter dokumentationen, mens milepælens tests køres igen, viser kortet **🧪 tester
  milepælen · ⏱ m:ss** med uret og det nyeste resultat, fx *Senest: M15.T3 bestået*; er gaten
  grøn, står der **⭐ bedømmer workeren**, mens worker-karakteren skrives. Statuskortet er fælles
  for alle faner.
- **Når den er stoppet**, siger kortet hvorfor og hvornår, fx *kl. 22:14 · Du satte pause efter
  opgaven*. Årsagen er det, der faktisk stoppede kørslen: dig (pause, Ctrl+C, stop ved et
  spørgsmål), planlæggeren der fandt målet nået, dagsbudgettet der slap op, eller en fejl.
  Fejl vises med rødt. Årsagen læses fra `.orch/STOPPED.json` eller findes i loggen, når
  kørslen blev sat på pause; kendes ingen, står der *ingen årsag registreret*.

På computeren viser bunden først milepælens beståede opgaver og anslået tid tilbage, fx **✅ 2/5 · ⏳ ≈ 12 min**, derefter tid på opgaven og forsøg, plus **📝 Tip** og **⏸ Pause**. På telefonen er bunden skjult, og delene står i **Hjem**.

- **Holdet** – mens subagenter arbejder, står op til tre figurer i bunden på computeren og i **Hjem** på telefonen:
  **BitCruncher** (en 8-bit-figur), **J-Rod** (en alien med en sølvpapirshat, der vokser med hans
  level) og **Boo** (et spøgelse). Hver står for én
  subagent og siger med få ord, hvad den laver (læser en fil, leder …). Når den slutter, siger den, at den er færdig et øjeblik, og dens plads kan gå
  til en ny subagent. Et tryk åbner dens profil på fanen **👾 Crew** (også fra figuren i
  loggen). Hver beholder sin figur, mens den arbejder, og de
  forsvinder, når forsøget slutter. En spejder, som orchestratoren selv sender ud før en stor
  opgave, forsvinder også, når dens oversigt kommer med i workerens prompt, eller når den fejler
  eller ikke giver nogen oversigt. På telefonen får de deres egen linje over knapperne. I loggen
  har hver række af subagenten den samme figurs navn, og den første og sidste siger også
  `agent · <navn>`.

- **Vigtige beskeder** – fejl, at dagsbudgettet er brugt op, at modellen går i ring, og at en opgave kører for længe, vises stort i bunden på computeren og i **Hjem** på telefonen i 12 timer, nyeste først, uanset om push er sat op. Beskeden viser klokkeslættet og hvor mange der er flere; tryk på den for at skjule den og ældre beskeder.

- **🧠 Planner → 🛠 Worker** ved siden af projektnavnet: mens kørslen er i gang, viser to små
  knapper planlæggeren og workeren på den aktuelle opgave, fx **🧠 Planner DeepSeek → 🛠 Worker
  Qwen4 35B · 64k**. Workeren kommer fra opgavens startlinje i loggen (ikon og model), med
  kørslens worker som reserve. På telefonen står knapperne under **Mere** (under Modeller),
  og ordene Planner og Worker udelades; de forsvinder, når den er stoppet. Worker-knappen
  viser også workerens hastighed på dens seneste
  modelkald, fx **⚡ 42 tok/s**. Et nyt forsøg med samme model beholder den seneste måling.
  Vælger du en anden worker eller model, mens kørslen er i gang, vises et gult mærke med ⏳ og
  den valgte models korte navn under worker-knappen, indtil kørslen tager den i brug fra næste
  opgave; så forsvinder det. På telefonen får mærket sin egen række under knapperne.
  Findes der ingen måling (en hurtig model med korte svar skriver sjældent i 3 sekunder), vises i
  stedet modellens nyeste hastighedstest med **≈**, og en hjælpetekst siger, at tallet kommer fra
  hastighedstesten. Giver live-proxyens opsummering kun kaldet i hele minutter (en
  ældre proxy), anslås hastigheden ud fra det og vises med **≈** foran. Tryk på en knap for at
  skifte: en liste åbner med valgene grupperet efter Claude Code, lokal og sky, hvor hver udbyder har sin egen overskrift under Sky (DeepSeek, OpenCode Go, NVIDIA og Google Gemini) (for
  workeren: Claude Opus eller Haiku til alle opgaver, alle opgaver i skyen, en lokal model,
  eller en lokal model med skyen som reserve). Valget gemmes
  med det samme og bruges fra næste opgave; den opgave, der kører, gøres færdig først. Hver
  model på listen viser sin fart fra den seneste hastighedstest, fx **⚡ 42 tok/s** (ravfarvet
  under 15 tok/s, og "svarede ikke", "nede" eller "fejlede" i rødt, når testen fejlede), med
  datoen tilføjet, når den ikke er målt i dag. Overskriften siger, at ⚡ er farten i den seneste
  hastighedstest. Hver model viser også et konteksttal, fx **256k** eller **1M**: hvor mange
  tokens modellen kan rumme. For en lokal planlægger er det altid 64k, som er det, den kører
  med; en cloud-worker bruger højst 256k af modellens kontekst. Lokale modellers tal kommer fra
  dsh-profilen; Strata's kommer fra dens egen model. For hver model viser et **💭**-mærke, hvilke
  tænkeniveauer den kan sættes til, fx **💭 lav · høj · maks**; hold musen over for at se
  modellens egen standard. I cloud-modellisterne er de to OpenCode Go-modeller, der bruger mindst af abonnementet pr. kald, mærket **billigst**, og de to, der bruger mest, **dyrest**, rangeret efter hvor mange kald loftet pr. 5 timer rækker til; DeepSeeks egne modeller er mærket **koster kredit**. Hold musen over et mærke for at se prisen pr. mio. tokens ind og ud og hvor mange kald på 5 timer, abonnementet rækker til. En worker med en worker-karakter viser også sit gennemsnit på tværs af alle
  projekter, fx **⭐ 7,5 (4)**: gennemsnittet og antal milepæle i parentes. Kun den bedste slags
  karakter, en model har, tæller: fra en dommer med review, fra en dommer uden review eller
  regnet ud fra tallene.
- **☁ Kun sky** – en kontakt ved siden af planlægger- og worker-knapperne, vist når Claude
  ikke er workeren (også mens projektet er stoppet). Til sender alle opgaver til skyen; fra
  kører kun på den lokale model. Valget gemmes med det samme og bruges fra næste opgave.
- **☀️ Skærm** ved siden af projektnavnet holder telefonens skærm tændt, mens siden er åben.
  Det kræver https (Tailscale-adressen) og husker dit valg. På telefonen er det kontakten
  **Hold skærmen tændt** under Mere.
- **📝 Tip** sender en besked til workeren. Din besked går forud for opgaven og dens "færdig
  når"; den føjes til workerens næste modelkald, mens den arbejder (via live-proxyen), og til
  alle senere forsøg på opgaven. En besked, der er skrevet før opgaven starter, gentages også i
  hvert modelkald, ligesom dem, der skrives undervejs. Reglerne for beskeden sendes i fuld
  længde i de tre første modelkald i et forsøg; derefter kun selve beskeden med en note om at
  følge den uden at nævne den igen og gå videre med opgaven, når den har gjort det, beskeden
  beder om. En ny besked sendes i fuld længde, og hvert forsøg starter forfra. Den har en kode,
  som kun orchestratoren kender, så tekst i en
  fil ikke kan udgive sig for at være en. Siger workeren, at den ikke kan følge den, får du en
  push, og beskeden står med **✋ workeren følger den ikke** under **Sendte beskeder**. Et tip
  fra planlæggeren går ikke forud for opgaven og gives kun én gang.
  Det samme vindue kan bede planlæggeren (den, du valgte i topbjælken) om ét konkret tip til projektet,
  med et valgfrit spørgsmål. Svaret viser en kort forklaring og beskeden til workeren. Et tip, du beder om her, sendes til workeren, så snart det er klar (også når vinduet er lukket), og arket viser **✓ Givet til workeren:**, når workeren har set det; indtil da står der **⏳ Lagt i kø til workeren (se Sendte beskeder nedenfor):**. Under **Sendte beskeder** står et tip, der aldrig nåede workeren, fordi opgaven blev færdig, med **⚠ <opgave> er færdig: aldrig givet til workeren**, og det kan fjernes med **Fjern**. Du kan fortryde det, til workeren har set det; så står der, ligesom når tippet ikke handler om kodningen, eller workeren gik i gang med en anden opgave imens, knapperne **📨 Send planlæggerens tip til workeren** og **✏️ Rediger først**, der lægger teksten i beskedfeltet, hvor du kan ændre den, før du sender.
  Kører der en opgave, hedder knappen **💡 Bed planlæggeren tjekke workeren**: planlæggeren ser, hvad workeren laver lige nu, ændringerne og testens output, og vurderer, om den er på rette kurs, kører i ring eller er på vildspor. Svaret viser vurderingen (✅ På rette kurs, 🔁 Kører i ring eller ↪ På vildspor). Er workeren på rette kurs, får den intet tip; ellers sendes tippet til den med det samme.
  Planlæggeren kører i baggrunden, og svaret gemmes i `.orch/PLANNER_TIP.json`, som ikke committes.
  Beder du om et nyt tip, skjules det forrige straks, så dets send-knap ikke kan sende det gamle tip.
  Mens planlæggeren arbejder, viser arket, hvor længe tippet har ventet (fra 5 sekunder). Efter 20 sekunder forklarer det, at en lokal model svarer på én ting ad gangen og kan stå i kø bag workeren, planlæggeren eller et andet program på pc'en; en cloud-planlægger siger efter 90 sekunder, at det tager længere tid end normalt. **⏹ Stop tippet** stopper processen, så kaldet også forsvinder fra køen hos Ollama; svar på et stoppet tip smides væk. Er svaret ikke kommet efter 15 minutter, vises det som fejlet.
- **💡 Ønske** beder planlæggeren om en ny funktion, som den tager med i næste milepæl med kode,
  test og dokumentation. Arket viser dine ønsker med status: venter på næste planlægning,
  planlagt i M*n*, udført, eller udskudt med planlæggerens begrundelse. Et ønske, der ikke var
  plads til i milepælen, venter og kommer selv med i næste milepæl (højst tre gange i træk) og
  står med *⏳ venter, ikke plads i M*n*: …*; et, der ikke kan lade sig gøre, bliver udsat med en
  push, så du kan vælge. At rette et ønske eller prøve det igen starter tællingen forfra.
  Ventende og udskudte ønsker kan rettes, prøves igen eller slettes; udførte kan fjernes. Et
  mærke viser, hvor mange der venter. Et planlagt ønske skrives ind i projektets mål.
  **✨ Gør ønsket mere præcist** beder først planlæggeren (den, du valgte i topbjælken) om at skrive
  ønsket om til en præcis bestilling. Forslaget viser også, hvad planlæggeren selv har valgt, og hvad
  du bør tage stilling til. **Brug forslaget** lægger det i tekstfeltet, hvor du kan rette det, før du
  sender det; **Kassér** fjerner det. Forslaget ligger i `.orch/WISHES_DRAFT.json`, som ikke committes.
- **⏸** stopper *efter denne opgave*, *efter denne milepæl* eller *på et bestemt tidspunkt*
  (ingen ny opgave starter efter det). Knappen viser, hvad der er valgt. På telefonen hedder
  knappen **⏹ Stop**; den åbner samme menu.
- **⛔ Nødstop** vises, mens orchestratoren kører. Tryk to gange: kørslen dræbes med det samme,
  og den aktuelle opgave gøres ikke færdig (dens ændringer forbliver ucommittede). Efter første
  tryk bliver knappen rød og siger *⚠ Tryk igen for at stoppe*; andet tryk skal komme 1–5
  sekunder senere – et hurtigt dobbelttryk tæller ikke. **⏸ Pause** (på telefonen **⏹ Stop**)
  gør opgaven færdig først.
- Når det viste projekt er stoppet, bliver samme knap grøn og hedder **▶ Start**. Den starter
  projektet. Kører et andet projekt, tilbyder arket kun at sætte det andet på pause først; kun ét
  projekt kører ad gangen, så det nye starter, når den kørende opgave er committet. Et projekt
  kan også sættes i kø.
- **🌅 Morgenkort** – efter en nats kørsel opsummerer et kort øverst, hvad der skete pr. projekt
  (bestået, fejlet, milepæle, pris, nedbrud). Detaljerne starter sammenfoldet; knappen ▾ åbner
  dem. Se [Push-beskeder](Push-Notifications-da).

## På telefonen

På telefonen har siden sit eget dashboard. Fanerne ligger i bunden: **Hjem**, **Plan**,
**Arbejde**, **Crew** og **Mere**.

- **Hjem** samler statuskortet med tre målere (workerens kontekst, planlæggerens kontekst og
  VRAM), milepælen med den aktuelle eller næste opgave, den efter og tiden, crewet, knapperne
  og **Seneste nyt**: de nyeste fem loglinjer, der er værd at vide, nyeste først, med fejl og
  beståede opgaver markeret. Workerens små værktøjsfejl vises ikke der. **Hele loggen ›** åbner loggen.
- **Arbejde** rummer **Log**, **Live** og **To-do**, valgt i en bjælke øverst i fanen.
- **Mere** rummer **Reviews**, **Orchestrator**, **System og forbrug**, **Indstillinger** og
  **Modeller og test**, knapperne til planlægger og worker og kontakten **Hold skærmen tændt**.
- En underside har en bjælke med **‹ Mere** og undersidens titel. Telefonens tilbage-knap går
  først tilbage inde i fanen.
- Stryg til siden for at skifte fane: Hjem, Plan, Arbejde (dens visninger), Crew og Mere;
  enderne stopper.

## På alle skærme undtagen telefonen

Alle skærme undtagen telefonen får computerens dashboard. Fanerne er en menu i venstre side:
**Hjem**, **Log**, **Live**, **Plan**, **Crew** og **Mere**; i et smalt vindue bliver menuen
til en stribe ikoner, og **To-do** står der også. **Mere** samler **Reviews**,
**Orchestrator**, **Dokumentation**, **System og forbrug**, **Indstillinger**,
**Modeller og test** og **Hold skærmen tændt**, og **Nulstil vinduernes størrelse**.

**Hjem** viser status og målere, milepælen, seneste nyt, **📍 Lige nu**,
**🗺️ Det store billede** og hvem der gennemgår arbejdet, alt på én skærm. Træk i de små
bjælker mellem vinduerne på Hjem, Live og Log for at ændre deres bredde, og i bjælkerne under
vinduerne på Hjem for at ændre højden. Et dobbeltklik giver ét vindue standardstørrelsen igen,
og **Mere → Nulstil vinduernes størrelse** nulstiller dem alle. Hver browser husker sine egne
størrelser.

Kortet **Hvem gennemgår arbejdet** på Hjem viser én linje for hver, der gennemgår arbejdet –
Test reviewer, Milepæl reviewer, Fejl reviewer, Worker reviewer og Snydvagt – med hvem der gør
det: en model, eller »fra«, »beregnet« eller »dig«. Klik på en linje for at vælge dens model i
samme vælger som planlægger og worker; valget gemmes med det samme og bruges fra næste opgave.
Et valg, kørslen ikke har taget endnu, står i ravfarvet med →. Linjen for det review, der kører
lige nu, er blå, og mens en kørsel er i gang, viser den, hvad kørslen bruger.

Kortene **📍 Lige nu** og **🗺️ Det store billede** læser direkte projektets filer og loggen, og
den valgte planlægger skriver forklaringen i almindeligt dansk:

- **📍 Lige nu**: et statusmærke (**Kører**, **Prøver igen**, **Venter på dig** eller
  **Stoppet**), forsøget og hvor længe opgaven har kørt, hvad opgaven går ud på, hvad der er
  gjort, og hvad der mangler, og hvad workeren døjer med. Punkterne under Gjort kommer kun
  fra det, en testkørsel, et review eller et værktøjssvar i loggen har vist. Planlæggeren får
  også den seneste testkørsels output, så den kan sige, hvorfor en test fejlede.
- **🗺️ Det store billede**: hvad du kan, når milepælen er færdig, de seneste hændelser og de
  næste opgaver.
- **👤 Skal du gøre noget?**: ja, hvis et spørgsmål venter på dig, ellers nej – eller at
  projektet er stoppet.
- **🧠 Planlægger og 🛠 Worker**: en hjerne og et tandhjul lyser op, mens planlæggeren og
  workeren arbejder – hjernen pulserer, tandhjulet drejer – med navn og hvad de laver, og hvor
  længe (fx **PLANLÆGGER**, **REVIEWER** eller **TÆNKER** med planlæggerens tekst, og
  **WORKER · arbejder på M1.T2**). Når de ikke arbejder, er kortene dæmpede og siger *holder
  fri*.

Planlæggeren bliver spurgt igen, når noget er sket: en ny opgave, et nyt forsøg, et spørgsmål
eller en ny hændelse i loggen. Den spørges højst én gang i minuttet, 5 minutter efter en
hændelse i loggen og 15 minutter, når workeren bare arbejder videre; efter en fejl venter
den 10 minutter, før den prøver igen. Med en lokal planlægger venter kortene, mens projektet
kører, så planlæggeren ikke tager grafikkortet fra workeren. Svaret ligger i `.orch/INFO.json`
(ikke i git) og vises kun, så længe det handler om den aktuelle opgave; siden spørger hvert 5.
sekund.

## Faner

### Log
Alt det, konsollen skriver, som læsbare rækker: tid, et ikon pr. slags linje, tekst. Hver opgave
er et kort, der kan foldes sammen, med statusfarve og mærker (kører / bestået / fejlet / sendt tilbage / stoppet,
forsøg, værktøjskald, varighed, model). Færdige kort folder sig selv sammen.
Tiden vises én gang pr. minut; hold musen over en række for at se dens egen. Værktøjskald får
et farvet mærke efter slags – læs, ret eller kør – og Ghidra og REA har deres egne (🐉 ghidra og
🧬 rea). Rækker lyser op, når musen er over dem.
Kontekstandelen vises kun, når den flytter sig (mindst 3 procentpoint, eller ved eller over
70 %), så en række ens procenter ikke roder loggen til. Workerens resultat (» RESULTAT) vises
som dens opsummeringstekst i stedet for rå JSON. Linjer fra en subagent bærer 🧩 og figurens navn på hver række; den første og sidste række siger også subagentens navn, fx `agent · spejder`. Gentager workeren det samme værktøjskald eller den samme bemærkning, samles det i én række med en tæller, fx ×3; en gentagen venten på et baggrundsjob (`job_output`, `wait_agent`) samles også, selv om en enkelt anden linje står imellem.

- Filtrene **Alle / Vigtige / Fejl**; **Fejl** viser antallet af advarsler (gul) og fejl (rød) i den
  viste log.
- **⇕** folder alle opgaver sammen, eller ud, når alle er foldet sammen.
- 🔍-søgning skjuler rækker, der ikke passer.
- Stier vises i forhold til projektet, filnavne med fed; lange værktøjslinjer fylder rækken og
  ender med "…"; klik på rækken for at se hele kommandoen.
- En 👁-linje fra billedværktøjet kan klikkes på (eller åbnes med Enter): et ark viser det billede eller de enkeltbilleder af videoen, som billedmodellen så, med spørgsmålet og svaret. Det kommer fra en kopi i `.orch/logs/vision` (de nyeste 200 pr. projekt). En ældre linje viser projektets fil, som den ser ud nu.
- **🧾 Opgavedetaljer**: commit-diffen, det sidste testoutput, reviewet, vagtens afgørelser og
  workerens svar. **🛡 Vagten** viser hver markeret ændring: hvad vagten reagerede på, om
  vagten eller du afgjorde det, dommeren og dens sikkerhed, opsummering, grunde og en eventuel
  besked til workeren. På en computer åbner de i en kolonne til højre for loggen; kolonnen er
  lige så høj som den synlige log og scroller selv.
- På telefonen står den åbne opgaves overskrift som én lav linje med id, titel og 🧾, og bliver
  stående lige under bjælken, mens loggen ruller – også når telefonens skrift er sat større.
  Foldede opgaver viser stadig status og model.

![Log på en computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-log.png)

### Live
Modellen, mens den arbejder, delt i tre:

- **💭 Overvejelser** – modellens tænkning, grupperet pr. modelkald. Hver runde er et blødt kort
  med én sammenhængende sidelinje; kode i tænkningen vises som kodeblokke, og `kode` i teksten
  og nummererede punkter fremhæves. Når en runde er foldet sammen, viser dens overskrift en kort
  forsmag på den første tanke.
- **🛠 Handlinger** – hvert modelkald er et kort med dets værktøjskald: læste filer, rettelser vist
  som en lille diff, skrevne filer, kørte kommandoer (med beskrivelsen og hele kommandoen, når
  den åbnes). Værktøjskald har farvede mærker efter slags (læs, ret, kør); et Ghidra-kald
  vises som 🐉 ghidra med kommandoens argumenter (fx decompile 0x401a20), og læsning af REA's
  overblik som 🧬 rea. En pause med `wait_agent` viser, hvad den venter på, og hvor længe,
som i Log. Et modelsvar i JSON
  (fx et review eller en plan) vises som rolig kode med feltnavnene fremhævet, ét fund pr. linje. En subagents modelkald er egne kort, mærket 🧩 med subagentens navn og opgave; dens egen to-do-liste vises ikke som workerens.
  Kortets overskrift bliver stående øverst, mens du ruller, og viser det nyeste værktøjskald i
  runden med samme mærke, så det ses uden at rulle; en lang mappe skæres til den sidste del.
- **📋 To-do** (højre side) – workerens egen to-do-liste, hvis den har lavet en, ellers planen og
  trinnene trukket ud af dens tænkning. Det aktuelle punkt står øverst, så de ventende, så de
  færdige; en ren nummereret plan beholder sin rækkefølge. Skridt-loggen står øverst, over
  planen fra overvejelserne, med det nyeste skridt øverst.

På telefonen viser Live kun 🛠 Handlinger, og 📋 To-do vælges i bjælken under Arbejde; i et
smalt vindue står To-do i venstre menu; 💭 Overvejelser vises ikke. På en bred skærm står de
tre ruder side om side som lige brede, faste kolonner, og der er ingen ekstra faner. "↓ nyeste"
genoptager at følge med.

![Live-visning på en computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-live.png)

### Plan
- **Træet til venstre:** alle milepæle med den nyeste først, deres status og hvor mange opgaver
  der er færdige. Den valgte milepæl er foldet ud til sine opgaver (**✓** bestået, **✕** fejlet,
  **↷** sprunget over, **↳** delt op i mindre opgaver, **▶** i gang). Klik på den igen for at
  folde den sammen. Ved mere end fem milepæle er der et felt, som finder en milepæl eller opgave.
- **Infovinduet til højre** forklarer det, du vælger. Indtil du vælger noget andet, følger det
  den aktuelle milepæl. På telefonen ser du træet først; tryk på en milepæl for at læse om den,
  og på **‹ Milepæle** for at komme tilbage.
- **Mens planlæggeren arbejder**, vises dens output live øverst i infovinduet: overskriften
  siger, om den læser opgaven, tænker eller skriver, og når svaret er færdigt, sammen med
  modellen og hvor længe siden der sidst kom nyt; en lokal model kan være et par minutter om
  at indlæse, før det første ord kommer. Det er den samme live-fil, som Live-fanen læser, og
  den forsvinder, når opgaverne tager over.
- **Før den første milepæl findes**, siger Plan-fanen, om planlæggeren allerede er i gang med
  den, eller at **▶ Start** laver den første.
- **En milepæl:** en kort tekst om, hvordan det går eller gik, med nøgletal for opgaver,
  arbejdstid, anslået resterende tid, forsøg og prisen i skyen. Derunder:
  - **🧪 Milepælens test** (på en milepæl med en bestået test): kører milepælens sidste beståede test (som regel den samlede gate) eller alle dens beståede tests igen, uden for sandkassen og på projektet, som det er nu. Viser hver tests resultat og udskrift og de filer, testen ændrede uden at committe, og kan stoppes. En kørsel, der startes imens, venter på testen.
  - **💡 Hvorfor denne milepæl?**: planlæggerens begrundelse.
  - **📋 Opgaver**: hvad hver opgave gav, eller dens mål, hvis den ikke er færdig. Den aktuelle
    opgave har en levende linje. Klik på en opgave for at læse mere.
  - **🙋 Dine ønsker**: dem, der er med i milepælen (✅), dem, der ikke var plads til i denne milepæl (⏳), og dem, der er udsat (⏭).
  - **⭐ Workerens karakter**: efter milepælen får hver model, der arbejdede i den, en karakter fra 1 til 10 med et par sætninger om, hvordan det gik, og hvad der kostede ekstra forsøg, plus op til tre plus- og minuspunkter. En linje nedenunder summerer de talte fakta: opgaver, forsøg, fejlede tests, gentagne værktøjskald og værktøjsfejl. En lille tekst siger, hvem der bedømte (*bedømt af Claude* eller *bedømt af DeepSeek*), eller at den er *regnet ud fra tallene*; har ingen reviewet milepælens arbejde, står der *· ingen review af arbejdet*. Slås fra med `ORCH_WORKER_SCORE=0`.
  - **🧐 Gennemgang af milepælen**: reviewerens opsummering og fund. Et fund viser, hvornår det sker (`Sker når: …`).
  - **🕒 Tidslinje**: alle forsøg på en tidsakse, farvet lokal / sky / Claude / fejlet.
- **En opgave:** dens status i én sætning, dens mål, hvad der kom ud af den, og fund fra
  gennemgangen. **🛠 Tekniske detaljer** har ændringerne, testens udskrift, testkommandoen,
  filerne og den besked, workeren fik. **🛡 Vagten** viser vagtens afgørelser.
- **🗺️ Overblik over projektet**: projektets mål, samlede tal og **📈 Milepælene side om side**:
  én bjælke pr. milepæl, så lang som workerens tid, farvet efter forsøg pr. opgave (gul fra 1,5,
  rød fra 2,5). Klik på en bjælke for at åbne milepælen.
- **🎯 Projektets mål** har knappen **✏️ Ret eller tilføj**: den åbner hele målet i et tekstfelt,
  så du kan rette det eller skrive nye punkter nederst. Det kan kun gemmes, mens projektet er
  stoppet. Rettelsen gælder fra den næste milepæl, der bliver planlagt; milepæle, der allerede er
  i planen, ændres ikke. Er målet blevet ændret et andet sted imens, bliver det ikke overskrevet,
  og du kan kopiere din tekst. En rettelse, der ikke er gemt, huskes, hvis vinduet lukkes.
- **🔧 Nyt eller reparation?** viser en bjælke over, hvor meget af tiden der gik til nyt arbejde,
  og hvor meget til at reparere tidligere arbejde (tests, dokumentation og review-fund), med en
  advarsel efter to reparationsmilepæle i træk. Planlæggeren mærker hver opgave som `product`
  eller `repair`; for ældre milepæle afgør titlen. En milepæl, der mest er reparation, står med
  **🔧 reparation** i træet, og når to i træk var det, advarer godkendelsesspørgsmålet, hvis den
  næste også er det.
- **↺ Start forfra** på den aktuelle milepæl nulstiller den: milepælens opgaver er de samme,
  og planen er den samme. På en ældre milepæl bringer **⏪ Rul tilbage hertil** projektet tilbage
  til før den; milepælene efter den går ud af planen, fordi de bygger på den. Det gamle arbejde
  bliver i git, og en kopi af planen gemmes i `.orch/logs/`. Arket giver disse valg:
  - **⏪ Rul filerne tilbage**, og kør milepælen igen: projektets filer bliver, som de var før
    milepælen. Det sker med et nyt git-commit, så historikken skrives ikke om; ændringer, der
    ikke er committet, gemmes med `git stash`. Arket viser hvor mange filer, og advarer, hvis
    commits orchestratoren ikke selv har lavet, også fjernes (de står på listen). Kan ikke
    bruges, når milepælens startpunkt ikke findes i git.
  - **🧠 Rul tilbage, og planlæg på ny**: planlæggeren foreslår en ny milepæl, som du godkender.
    På den aktuelle milepæl går den også ud af planen.
  - **📁 Behold filerne**: opgaverne køres igen oven på det, der allerede er lavet. Kun på den
    aktuelle milepæl.
  Når milepæle går ud af planen, venter deres ønsker igen på planlæggeren, og linjer i målet
  mærket med dem tages ud; med **planlæg på ny** venter den valgte milepæls ønsker også igen, og
  når den køres igen, bliver dens udførte ønsker planlagt på ny. Kører en kørsel, stoppes den med
  det samme og startes igen; kører et andet projekt, nulstilles milepælen, og du trykker ▶ Start,
  når det er færdigt. En opgave, der blev delt op, kører igen som sin forælder, og en opgave, der
  blev eskaleret til skyen, starter igen på den lokale worker. Review, karakter, doc-gate og
  sluttidspunkt ryddes. En genstart kræver et tryk mere. Knappen vises ikke, før milepælen er
  godkendt.
- **🗑 Slet opgave** fjerner en opgave, der ikke er begyndt, fra den aktuelle milepæl. Kører
  projektet, fjernes opgaven, før workeren går i gang med næste opgave, og opgaven står med
  **🗑 slettes**. Milepælens eneste opgave kan ikke slettes; brug **⏪** for at få milepælen
  planlagt på ny. Det kræver et tryk mere.

### Orchestrator
Viser, hvad workeren får besked om. På en bred skærm står kortene ved siden af hinanden – to kolonner fra 900 px og tre fra 1600 px -, og hver indstilling har navn og hjælpetekst til venstre og feltet til højre:

- **🔬 Reverse engineering** – et kort øverst med knappen **Vælg et program**, der åbner samme ark som i projektvælgeren; se [Reverse engineering](Reverse-Engineering-da).
- **Ekstra regler til workeren** – dine egne regler, gemt med indstillingerne (`worker_extra_rules`, højst 4000 tegn) og sat sidst i prompten til hvert worker-forsøg fra det næste forsøg. Et forsøg, der kører nu, bruger de gamle regler.
- **👁 Billeder og video** – modellen, der beskriver billeder og video for workeren. Vælg mellem **Qwen4 35B** (standard: grundigere, men 37 GB, så et opslag kan tage minutter, og Strata holder pause imens) og **Qwen 2.5 VL 7B** (lille og hurtig; ligger ved siden af workerens model – på grafikkortet når det er frit, ellers på CPU'en). Valget gælder alle projekter fra næste opslag, og en model, Ollama ikke har hentet, kan ikke vælges.
- **🎓 Lærte regler** – regler, som worker-modellen har "lært" ud fra sine egne svagheder. Når test-reviewet, eller rapport-reviewet i reverse engineering-projekter, bliver ved med at sende modellens opgaver tilbage for den samme slags fejl (mindst tre opgaver fra to milepæle), foreslår en dommer en kort regel mod den mest udbredte slags; den må skærpe en af workerens faste regler (vist med **Skærper en fast regel**), og en regel, der nævner en fil, et navn, en milepæl eller et af projektets egne udtryk, eller bruger et eksempel fra et projekt, afvises. En regel kan begrænses til opgaver om reverse engineering eller firmware med **Kun reverse eng.** og sættes tilbage til alle opgaver med **Til alle opgaver**. Ellers foreslår en dommer en kort regel, når den samme svaghed går igen i mindst to milepæles karakter-review. En opgave tæller også som sendt tilbage, når workeren fik fundene, mens den stadig var på opgaven, og rettede dem. Forslaget venter, til du godkender det med **✔ Brug**, retter det med **✎ Ret** eller afviser det med **✕ Afvis**. En afvist regel foreslås ikke igen og kan bruges alligevel med **↩ Brug alligevel**; en godkendt regel kan fjernes med **✕ Fjern**. Reglerne hører til modellen, ikke projektet, og bruges fra næste forsøg i alle projekter, uanset kontekststørrelse eller placering (kontekststørrelsen i en lokal models navn betyder ikke noget; den samme model deler regler i Ollama, Strata og skyen); en regel fra test-reviewene viser, hvor mange opgaver der blev sendt tilbage før og efter den blev godkendt, og den anden slags viser modellens gennemsnitskarakter før og efter. Et mærke på fanen viser, hvor mange forslag der venter. Højst 8 godkendte regler pr. model. Slås fra under ⚙ → Kontrol.
- **Kørsel og budget** (i grupperne **Grænser**, **Sky** og **Review**) – **Worker-timeout (minutter)**: hvor længe en worker må køre på ét forsøg, før det stoppes (5–600; standard 150 min for dsh og 90 min for Hermes). **Dagsbudget for DeepSeek ($)**: dagligt budget til DeepSeek (0–1000; tomt = intet loft); når det er brugt, kører resten af døgnet lokalt, og det tæller alle projekter. **Review af milepæl**, **Review af tests** og **Review af rapporter** (review af analyserapporterne i reverse engineering-projekter): Til eller Fra (standard Standard = Til; rapport-review er Fra som standard, men Til i nye reverse engineering-projekter, der må bruge skyen, og vigtige fund går til workeren én gang; rapport-review virker kun, når programmet har kildekode, ikke for maskinkode). **Karakter til workeren**: Claude, DeepSeek eller Fra (standard Claude); efter hver milepæl får worker-modellen et kort review og 1–10, og kan dommeren ikke svare, regnes karakteren ud fra tallene. **Lærte regler**: Til eller Fra (standard Til); foreslår en regel, når test-reviewet bliver ved med at sende modellens opgaver tilbage for den samme slags fejl, eller når den samme svaghed går igen i worker-modellens reviews, og bruger de godkendte regler i projektet. Kræver test-review eller karakter til workeren. Fra: ingen forslag, og reglerne bruges ikke her. **Højst ☁-opgaver pr. milepæl**: 0–50; standard 4. **Cloud-worker**: Til, Fra eller Kun sky; Til sender de svære opgaver og opgaven efter 2 fejl til skyen og koster API-kredit. **Worker-tænkning**: Fra, Lav, Mellem, Høj eller Maks (standard: modellens egen standard). Virker med lokale modeller (Ollama, Strata, Hermes), Claude Code og sky-modellerne; mangler modellen niveauet, bruges det nærmeste, og afviser serveren det, spørges der igen uden. Skruer du ned, gælder det ikke svære opgaver, der sendes videre til skyen eller Claude. **Claude som worker efter fejl**: Aldrig, 2–5 (standard 3); efter så mange fejlede forsøg kører næste forsøg på Claude Code på dit abonnement. **Gem kørsel** gemmer dem alle, og de bruges fra næste opgave.
- **Cloud-modelpulje** – de cloud-modeller, orchestratoren vælger imellem til cloud-opgaver. Hver model viser udbyder, tilstand (**klar**, **langsom** eller **nede**), test-point, hastighed og, når den er nede, fejlen; **▲ ▼** flytter den, og **✕** fjerner den. Tilføj en med en udbyder (**NVIDIA (gratis)**, **Gemini (gratis kvote)**, **OpenCode Go (abonnement)** eller **DeepSeek (betalt)**) og et modelnavn, tryk **Tilføj**, og gem med **Gem pulje**. For hver cloud-opgave tager orchestratoren den bedste: modeller, der ikke er nede, først, efter test-point afrundet til nærmeste 5, en model uden ekstra pris (NVIDIA, Gemini eller OpenCode Go) før betalt DeepSeek ved lige point; en model, der fejler, springes over i 30 min., og en langsom model bruges sidst. Højst 20 modeller; en tom liste (eller alle nede) bruger den valgte cloud-model.
- **Workerens faste regler** – sådan står reglerne i koden. `{CTX}` er workerens kontekstvindue, `{USABLE}` ca. 70 % af det; orchestratoren indsætter de rigtige tal.
- **Prompt for et worker-forsøg** – de seneste gemte worker-prompts, én pr. forsøg (hvert forsøg starter med ny, tom kontekst). Hvert forsøg viser også hvilken worker og model det fik, og et mærke **⇄ model skiftet**, hvis modellen er skiftet siden sidste forsøg. Tryk på et for at se den præcise prompt, det fik, og oplysningerne om forsøget: worker, model, kontekststørrelse, ny tom kontekst, om det er efter en fejl, og hvad modellen er skiftet fra. På en bred skærm åbner prompten ved siden af listen.

- **Craft Anything til workeren** – Til eller Fra (standard: Fra, men Til i nye reverse engineering-projekter, ikke for Amiga-programmer): giver workeren (dsh eller Claude, ikke Hermes) Craft Anythings læseværktøjer til færdige programmer, kun filer i projektmappen; lægger ca. 4.300 tokens til hvert modelkald.

### Reviews
Fanen **⭐ Reviews** viser worker-modellernes karakterer på tværs af alle projekter. Øverst viser én knap pr. model dens gennemsnit (grønt fra 8, gult fra 5, rødt derunder) og hvor mange gange den er bedømt; tryk på en for kun at se den models reviews. En rullemenu filtrerer efter projekt, og **Kun under 6** viser de lave karakterer alene. Nedenunder står hvert review med nyeste først: karakteren ud af 10, model, projekt, milepæl og dato, reviewets tekst, op til fire plus- og minuspunkter og tallene bag. Snittet øverst tæller kun modellens bedst underbyggede karakterer: bedømt med review, ellers bedømt, ellers udregnet.

### Dokumentation
Et filtræ til venstre og en læsevisning til højre. Træet viser dokumentationsfilerne i det viste projekt, dets wiki-kopi i `.wiki-cache`, orchestratorens egen dokumentation og dens wiki-kopi: Markdown (`.md`, `.markdown`) og reStructuredText samt `README`, `LICENSE`, `CHANGELOG`, `HANDOVER` og lignende (også som `.txt`). Filer, git ignorerer, mapper som `node_modules` samt skjulte filer er udeladt.

- Feltet **Find en fil …** filtrerer efter sti, og **⇕** folder eller åbner alle mapper.
- Vælg en fil for at læse den: Markdown vises formateret med overskrifter, lister, tabeller, kodeblokke, opgavelister og billeder; andre dokumentfiler som ren tekst. Et link til et andet dokument på listen åbner det, et overskriftslink hopper ned på siden, og eksterne links åbnes i en ny fane. Overskriften viser filens ændringstid og størrelse.
- Fanen husker den sidste fil, du åbnede. Første gang vælger den `README.da.md`, `README.md` eller `HANDOVER.md` fra projektet, hvis en findes, ellers den første fil på listen.
- Fanen vises på alle skærme undtagen telefonen.
- Kun de viste dokumentfiler kan læses – ikke kildekode, indstillinger eller nøgler. Et dokument over 2 MB vises afkortet fra begyndelsen med en note, og billeder over 15 MB vises ikke.

### Crew
Fanen **👾 Crew** viser en profil for hver af de tre figurer, der spiller workerens subagenter:
**BitCruncher**, **J-Rod** og **Boo**. Det er kun for sjov: intet i en profil ændrer, hvad en
subagent gør, eller hvad den får at vide.

- Med dsh-workeren har fanen også kontakter til spejderen før store opgaver, **🧩 Spejder før store opgaver**, og til workerens egne subagenter, **🤝 Workerens egne subagenter**. Spejderkontakten: Til, en hjælper finder stederne i koden, før workeren går i gang med en opgave, hvis filer fylder mindst 50 KB tekst; Fra, workeren går i gang med det samme og finder selv stederne. Subagentkontakten: Til, workeren må selv sende hjælpere ud; Fra, får den slet ikke værktøjerne, og reglen om dem er ikke i dens prompt. Spejderen har sin egen kontakt. Valgene gemmes med det samme og bruges fra næste opgave, og kontakterne vises ikke med en anden worker.
- Et kort viser figuren, dens level og titel, hvor mange gange den har været på arbejde
  (`Har været på arbejde N gange`), en bjælke mod næste level (et level tager 3, 17,
  47, 96 … løste opgaver), et motto, en kort biografi og nogle få fakta – og, når den er på
  arbejde lige nu, subagentens opgave og dens værktøjskald.
- Tallene er fælles for alle projekter og ligger i `crew.json` i orchestrator-mappen (ikke i
  git): løste og fejlede opgaver (en subagent, der svarer "intet svar", eller som aldrig kommer
  tilbage, tæller som fejlet), åbnede filer, søgninger, skrevne tokens, hvor mange gange
  figuren har været på arbejde, hvor mange gange vagten tog den på fersk gerning i at ville
  mere end at læse og søge, opgaver taget mellem midnat og kl. 5, den hurtigste løste opgave
  og den seneste opgave med projekt og tidspunkt.
- En subagent får en af de ledige figurer tilfældigt og beholder sin figur, når den fortsætter.
  Hver figur har sine egne tal. Højst tre subagenter har en figur ad gangen; en fjerde får
  ingen.
  Figurens navn står på hver række af subagenten i loggen, og den første og sidste siger også
  `agent · <navn>`, så log, bundbjælke og tal passer sammen.
- Hver figur har badges: syv fælles (den første løste opgave, en opgave mellem midnat og kl. 5,
  en opgave på højst 15 sekunder, alle tre på arbejde samtidig, taget på fersk gerning af
  vagten, 250 åbnede filer, 100 løste opgaver) og ét af sine egne (BitCruncher: 65.536 tokens
  skrevet; J-Rod: 51 løste opgaver; Boo: 13 løste opgaver). Et optjent badge er i farver; de
  andre er grå, og når musen er over (eller du trykker), står der, hvordan man får det.
- Når en figur stiger til et nyt level, siger en toast det.
- På telefonen er **Crew** en af fanerne i bunden; du kan også trykke på en figur i Hjem
  eller i loggen for at åbne dens profil.

### Indstillinger
Indstillingerne åbnes fra **Mere**: **System og forbrug** (system), **Indstillinger** (kørsel)
og **Modeller og test** (modeller og test) viser hver sin del.

Planlæggeren og workeren (med deres modeller) vælges med de to knapper øverst på siden;
begge kan også sættes under ⚙. De tre felter øverst på ⚙ (planlægger, worker og sky) er også
knapper, der åbner vælgeren: planlægger-knappen viser alle lokale modeller, worker-knappen
viser sky-modellen ved «kun sky», og sky-knappen vælger, hvornår skyen bruges, og hvilken
cloud-model (med Claude som worker: kun til reviews). Ugemte ændringer i formularen bliver
stående. Under ⚙ vælger du planlæggeren (DeepSeek, Claude, NVIDIA,
Gemini, OpenCode Go eller lokal) og Claude-modellen til planlæggeren (Opus, Sonnet eller Haiku; standard er den model,
Claude Code selv står til), workeren (dsh, Hermes eller Claude, og
for Claude Opus eller Haiku), cloud-workeren (til / fra / kun sky) og dens udbyder, den lokale
model til Hermes, cloud-workerens model, planlægger-modellen til DeepSeek og til en lokal
model, planlægger-tænkning, worker-tænkning, højst antal ☁-opgaver pr. milepæl, reviews, spejderen før store opgaver, worker-timeout og
hvornår en lang opgave sender besked. Tryk så **Gem**.

Cloud-workerens udbyder er DeepSeek, NVIDIA NIM, Google Gemini eller OpenCode Go. Planlæggeren har sit
eget valg (DeepSeek, NVIDIA, Gemini, OpenCode Go, Claude eller lokal), både under ⚙ og i
planlægger-knappen øverst, mens et projekt kører. Med NVIDIA kommer planlæggerens model fra
NVIDIA-modellerne, med Nemotron 3.5 Super 120B som standard; med Gemini kommer den fra
Gemini-modellerne (Gemini 3.8 Flash som standard), som har en gratis kvote med loft pr. minut
og pr. dag. Med Claude kører den via Claude Code CLI på dit abonnement, og du kan vælge Opus,
Sonnet eller Haiku under **Claude-model som planlægger** (standard: den model, Claude Code
selv står til). Med Claude som worker til alle opgaver bruges DeepSeek kun til reviews.
Milepæls- og fejl-reviews bruger DeepSeek som standard; under **Hvem gennemgår milepælen**,
**Hvem hjælper, når en test fejler**, **Hvem er dommer for vagten** og **Karakter til
workeren** kan hver opgave få sin egen model, og **Test-review-model (DeepSeek)** vælger
DeepSeek-modellen til test-reviewet. Valgene gemmes med det samme. Under **Hvem laver test- og
rapport-review** kan du vælge Claude, NVIDIA, Gemini, OpenCode Go eller en lokal model i stedet, og en
lokal virker også med `--no-cloud`. Fejl-revieweren kan ikke være lokal. Claude kører på dit
abonnement (Opus, Sonnet eller Haiku), og DeepSeek tager over, når den ikke svarer. Gemini venter ved minutgrænsen og falder tilbage til DeepSeek, når den er nede,
eller dagens kvote er brugt op, med mindre `ORCH_NO_FALLBACK` er sat. Under ⚙ → Kontrol er
**Vagten afgør klare sager selv** slået til som standard og kan slås fra, så vagten altid
spørger dig. Under ⚙ kan du også vælge, efter hvor mange fejlede forsøg (0, 2–5; standard 3)
Claude Code tager over som worker; den bruger modellen, der er valgt under **Claude-model
som planlægger**. Listen over cloud-modeller følger den valgte udbyder (NVIDIA: 4 modeller,
bl.a. Nemotron 3.5 Super 120B og Nemotron 3 Ultra 550B A55B; Gemini: 6
modeller; OpenCode Go: 6 modeller, bl.a. `deepseek-v4.1-flash`), og standarden følger også med; en model, der er gemt fra en anden udbyder før et
skift, bruges ikke.

**Planlægger-tænkning** vælger, hvor meget planlæggeren tænker, når den planlægger en milepæl:
Fra, Lav, Mellem, Høj eller Maks (standard: modellens egen standard). Det virker med DeepSeek,
Claude, NVIDIA, Gemini, OpenCode Go og lokale modeller. Mangler modellen niveauet, bruges det nærmeste, og
afviser udbyderen det, planlægges der med modellens egen standard. 💭 på modellisten viser, hvad
hver model kan sættes til.

**Worker-tænkning** vælger, hvor meget workeren tænker: Fra, Lav, Mellem, Høj eller Maks
(standard: modellens egen standard). Det virker med lokale modeller (Ollama, Strata, Hermes),
Claude Code og sky-modellerne. Mangler modellen niveauet, bruges det nærmeste, og afviser
serveren det, spørges der igen uden. Skruer du ned, gælder det ikke svære opgaver, der sendes
videre til skyen eller Claude.

- Forvalg: **Kun lokalt**, **Standard**, **Maks kvalitet**. De sætter også planlæggeren; **Maks kvalitet** sætter også Planlægger-tænkning og Worker-tænkning til Maks.
- Modelvælgeren viser kontekststørrelse, parametre, størrelse på disken, om modellen er i
  hukommelsen, et skøn over hvor meget af den der kan være på GPU'en, og målt beståelsesrate og
  hastighed. For hver model viser et **💭**-mærke, hvad dens tænkning kan sættes til.
  Modelnavne vises i en læsbar form, fx **Qwen4 35B · 64k**; hold musen over for at se
  det rå navn. Er Strata installeret, står dens model i worker-listen med mærket **⚡ egen server ·
  hurtigst på dette grafikkort**.
- Gemmes i `<project>/.orch/settings.json` (ikke i git). Orchestratoren opdager ændringen mellem
  to opgaver og genstarter sig selv med den; den kørende opgave gøres færdig først. Indstillinger
  på siden vinder over `run`-flag. "Nulstil" sætter standardværdierne tilbage.
- **Dagsbudget** for DeepSeek – se [Cloud-worker og reviews](Cloud-Worker-and-Reviews-da).
- **🧭 Stående instrukser** – dine egne regler til planlæggeren, fx "brug kun standardbiblioteket"
  eller "hold opgavetekster korte". De kommer med i planlæggerens kontekst ved hver ny milepæl.
  Gemmes i `<project>/.orch/USER_NOTE.txt` (ikke i git); tom = ingen.
- Kort for **system** (GPU, VRAM, RAM, indlæste modeller – også en indlæst Strata-model, der
  frigives efter 10 minutter uden brug og har sin egen **⏏ Frigiv**-knap – og med DeepSeek kontoens saldo, og med en OpenCode Go-nøgle hvor meget af Go-loftet (5 timer, uge, måned) der er brugt),
  **modeller i praksis** (beståelsesrate, tokens/s, pris pr. opgave – talt op fra loggene – og
  hver models ⭐-karakter med en liste, der kan foldes ud, med karakterer og reviews pr.
  milepæl),
  **🧪 modeltest** (test en model på faste opgaver, sæt flere modeller i kø og sammenlign dem på
  en resultattavle – se [Modeltest](Model-Test-da)), **⚡ hastighedstest** (se
  [Hastighedstest](#hastighedstest)), **DeepSeek-forbrug** (i dag, måned, pr. milepæl, pr.
  projekt) og **push**-valg.
- **🔥 Hold varm 30 min / Frigiv** ved lokale modeller indlæser en model i hukommelsen på forhånd
  (så første opgave ikke venter på, at den indlæses) eller frigør GPU'en igen. For Strata starter
  Hold varm Strata, og Frigiv får den til at slippe grafikkortet. Mens en kørsel
  bruger en lokal model, bliver du bedt om at bekræfte, da indlæsning af en anden model kan
  skubbe den ud.

### Hastighedstest

Under ⚙, under modeltesten, står kortet **⚡ Hvor hurtig er modellen nu?**. Vælg en model
(gratis NVIDIA, Google Gemini med gratis kvote, OpenCode Go eller betalt DeepSeek) og tryk **⚡ Test nu**: den sender den samme tekstopgave
3 gange og måler tokens pr. sekund. Mens testen kører, viser kortet et snurrende hjul, uret og
modellens navn, og hvilken kørsel den er på; **⛔ Stop** stopper den. Svarer modellen ikke inden
for 90 sekunder, stopper testen selv. Resultatet viser tokens/s, hvor lang tid det første ord
tog, og hver kørsel – og om det er hurtigere (▲ fra 15 %) eller langsommere (▼) end normalt,
dvs. gennemsnittet af modellens op til 20 gode kørsler før denne test. En fejl vises i
almindelige ord, fx *Svarer ikke (ventede 90 sekunder)* eller *For mange kald lige nu (429)*.
Er modellen målt på flere dage, viser et par bjælker gennemsnittet pr. dag. Kører en anden
test, kan du se den og teste denne model, når den er færdig; listen over modeller viser hver
models seneste resultat, og samme fart vises ved modellen i planlægger- og worker-listen øverst
på siden.

Et flueben i kortet tester alle de gratis NVIDIA-modeller hver 8. time, mens websiden kører.
Det er slået fra fra start, og under fluebenet står, hvornår næste test starter. Testen tager
5–20 minutter og kræver, at pc'en er tændt. En fuld test, du selv starter, tæller også, så
næste automatiske test først er 8 timer efter. Er en modeltest eller en anden hastighedstest
i gang, venter den. Slår du fluebenet fra, husker den, hvornår den sidst testede.

Kortet **⚡ Hastighedstest af flere modeller** nedenfor måler, hvor hurtigt
modeller skriver. Sæt flueben ved cloud-modellerne (DeepSeek Flash, NVIDIA-modellerne,
Gemini-modellerne og OpenCode Go-modellerne; Gemini-modellerne er ikke sat til fra start, fordi deres gratis kvote er
lille) og/eller vælg en lokal Ollama-model, vælg 1, 2, 3 eller 5 kørsler pr. model og tryk
**⚡ Start hastighedstest**. Hver model får samme tekstopgave uden værktøjer og uden bedømmelse.
Resultatlisten viser gennemsnitlig tokens/s og svartid pr. model (de sidste 20 kørsler for hver)
med en bjælke, antal kørsler og eventuelle fejl. **⛔ Stop hastighedstesten** stopper den. En
model, der ikke svarer inden for 90 sekunder, tæller som en fejlet kørsel, og dens resterende
kørsler springes over, så et dødt endpoint ikke holder de andre op. Den køres bedst, når
modeltesten ikke bruger de samme modeller. Samme test kan køres fra kommandolinjen med
`speed_test.py` (se [Kommandoer](Commands-da)).

## Spørgsmål

Når orchestratoren har brug for dig, glider et ark op med en overskrift, der afhænger af
spørgsmålets type (godkend ny milepæl, milepæl færdig, fastlåst, mistænkelig ændring …):

- Én knap pr. svar, hver med en linje, der forklarer, hvad den gør. Stop kræver to tryk.
- Når spørgsmålet er, at en milepæl er færdig, vises det fulde karakter-kort for den (karakter,
  review og plus/minus) over svarfeltet.
- "📋 Hvad skete der" – loglinjerne før spørgsmålet.
- "🧾 Ændringer" – den git-diff, det drejer sig om.
- Et tekstfelt til dit eget svar (med forslag, seneste svar og diktering), som for en milepæl
  betyder rettelser til planen.
- Arket kan minimeres til en lille knap og besvares senere. Fanens titel får et ❓.
- **🧭 Spørg planlæggeren, hvad du skal svare** sender spørgsmålet, opgaven, loggen og de
  seneste ændringer til planlæggeren. Den forklarer, hvad spørgsmålet handler om, anbefaler et
  svar og markerer den knap med 🧭 anbefalet; et skrevet svar, den foreslår, kan sættes i
  svarfeltet. Den svarer aldrig selv. Står der noget i svarfeltet, får planlæggeren det med.
  Ved en opgave, der bestod uden ændringer, kan du også skrive en besked til workeren, som så
  prøver igen med den.

- Ved en mistænkelig ændring kan en dommer (planlæggeren, eller Claude når planlæggeren er
  lokal) allerede have afgjort den eller givet en anbefaling. **🔬 Send til Claude for analyse**
  beder dommeren om en anbefaling; foreslår den at sende den tilbage, vises **📨 Send Claudes
  besked til workeren**.
  Se [Sikkerhed og snydevagten](Safety-and-the-Cheat-Guard-da).

Svaret går samme vej som `svar`-kommandoen. Du kan også svare direkte fra push-beskeden – se
[Push-beskeder](Push-Notifications-da).

## Flere projekter

Tryk på projektnavnet øverst ("MitProjekt ▾"):

- **Status** pr. projekt: 🟢 kører, ❓ venter på dig, ⏸ pause efter opgaven, ⏹ stoppet, plus
  milepæl, fremskridt og hvornår det sidst var aktivt.
- **👁 Vis** – se det projekt i alle faner. ⚙-indstillinger gælder for det projekt, du ser.
- **▶ Start** – starter `run` på det projekt i et nyt vindue på pc'en. Kører et andet projekt,
  tilbyder arket kun at sætte det andet på pause først; det nye starter så selv, når den kørende
  opgave er committet ("⏳ X starter efter Y"; **✕ Fortryd kø** annullerer). Kun ét projekt kører
  ad gangen.
- **⏸ Pause / ▶ Fortryd pause** – sæt det valgte projekt på pause eller fortryd pausen. På telefonen hedder knapperne **⏹ Stop** og **▶ Fortryd stop**, og mærkatet siger **⏹ stop efter opgaven**; pc'en siger Pause.
- **➕ Kø** – sæt et stoppet projekt i kø; det starter selv, når det kørende stopper, og kun når
  ingen andre projekter kører. **⬆** flytter det op, **✕ Ud af køen** tager det ud. Køen vises
  under navnet.
- **🗑 Slet** – på et stoppet projekt, der ikke er i kø: fjern det fra listen, eller læg også
  mappen i Papirkurven. Filerne bliver liggende, når det kun fjernes fra listen, og projektet
  kommer på listen igen, næste gang det køres. Før mappen slettes, viser arket dens sti, antal
  filer og størrelse og advarer om ændringer uden commit, commits der ikke er pushet, og at der
  ikke er en kopi i gits remotes. En mappe, der indeholder orchestratoren, din brugerprofil, en
  af Windows' egne mapper eller et andet projekt, slettes aldrig herfra. Sletning af mappen
  kræver et tryk mere.
- **➕ Tilføj projekt** – øverst i projektvælgeren. Vælg **📁 Fra computeren** og en mappe: en mappe, der allerede har en plan (`.orch/plan.json`), kommer på listen som den er; enhver anden mappe får en plan med det mål, du skriver (højst 100.000 tegn), og bliver et git-projekt, hvis den ikke er det. Filerne bliver så committet én gang på pc'en (højst 5.000 filer og 500 MB; mangler der en `.gitignore`, laves en, der holder `node_modules/`, `__pycache__/`, `.venv/`, `venv/`, `.env`, `.env.*`, `*.pem` og `*.key` ude). I et eksisterende git-projekt committes kun `.gitignore` og `.orch/plan.json`; dine egne ændringer røres ikke. Vælg **🐙 Fra din GitHub** for at se dine egne repositories (nyeste først, med søgning) og hente ét til sin egen mappe under en mappe, du vælger (ved siden af orchestratoren som standard): et repository, der allerede er på listen, står som sådan, og et, der allerede ligger på pc'en, åbnes i stedet for at blive hentet. En hentning viser hvor langt den er, og fortsætter, hvis du lukker arket. Det kræver GitHub CLI (`gh`) installeret og logget ind (`gh auth login`). En mappe, der bliver et git-projekt, committes kun på pc'en; intet sendes til GitHub. Når projektet er på listen, kan du åbne det eller starte det med det samme.

Kører et andet projekt end det viste, eller venter det på svar, står det i en bjælke over
fanerne, fx **🟢 <navn> kører** eller **❓ <navn> venter på dit svar**, med **👁 Vis**. Ét tryk
skifter til det projekt. En kørsel startet i en anden browser ændrer ikke, hvilket projekt
den her browser viser.

Øverst i projektvælgeren står **➕ Tilføj projekt** (se ovenfor) og **🔬 Reverse engineer et program**. Det reverse engineering-ark åbner, hvor du
vælger én eller flere programfiler (op til 20; Ctrl+klik; de skal være af samme slags), skriver hvad du vil vide, eventuelt giver projektet et navn, vælger en
arbejdsmappe under **Arbejdsmappe** (hver analyse får sin egen undermappe i den), vælger
planlæggeren under **Planlægger** (DeepSeek, Claude med Opus, Sonnet eller Haiku, en
NVIDIA-model, en Gemini-model eller den lokale model), vælger workeren under **Worker**
(DeepSeek Flash, Claude med Opus eller Haiku, en NVIDIA-model, en Gemini-model eller en lokal
model) og sætter flueben ved **Brug kun
den lokale model, så intet af koden sendes til skyen**; det låser planlæggeren til den lokale
model og viser kun lokale modeller til workeren. Filtypen vælger
værktøjerne, og et manglende værktøj har en **⬇ Hent**-knap; **📂 Browse** åbner filvinduet på
selve pc'en, mens en filbrowser åbner i selve siden fra en anden enhed, eller du vælger én eller flere filer
fra enhedens eget lager, som sendes én efter én i stykker på 4 MB med statuslinje. Programmerne læses kun,
startes eller installeres aldrig. Jobbet kører i baggrunden på pc'en, så du kan lukke arket; når det er
færdigt, starter du analysen fra arket. Se [Reverse engineering](Reverse-Engineering-da).

Overskriften viser altid det projekt, du ser på; skifter det kørende projekt, genindlæser siden
sig selv, så navn, log og spørgsmål passer.

Et projekt kommer på listen, når du kører `init` eller `run` på det (`projects.json`, ikke i git).

## Den fælles side, der altid kører

Siden kører også i baggrunden (`pythonw.exe`, uden vindue) og viser alle projekter, når intet
kører. `autostart.ps1` starter den, når du logger ind i Windows, og laver en opgave i Windows'
Opgavestyring, der starter den igen inden for et minut, hvis den bliver lukket. Siden hører så
ikke til det program, den blev startet fra, og bliver oppe, når det program slutter. `web --stop`
holder den stoppet, til du selv starter den; `web --restart` starter den igen uden at røre
projekterne, der kører. Ejer en `run` allerede porten,
venter den fælles side og tager over, når kørslen slutter. Den kan kun starte
`orchestrator.py run` på projekter på listen, og kun med nøglen.

Fordi den ikke har et vindue, går dens output til `web-service.log` i orchestrator-mappen: en
linje, når den starter (*Fælles webside starter (pid …, port …) …*), og *Websiden stopper.*, når
den stopper. Så kan man se, hvorfor den stoppede.

Start den via autostart-genvejen og ikke fra en terminal eller et andet program: lukker eller
genstarter det program, lukker Windows også websiden og den kørsel, den har startet.

## Godt at vide

- **Stryg til siden** – på telefonen skifter et stryg til venstre til næste fane og til højre til den forrige; den første og sidste fane er enderne. Kodeblokke og tabeller, der selv kan rulles sidelæns, tekstfelter, markeret tekst og skærmens kanter skifter ikke fane.
- **🎤 Diktering** – hvert felt til fri tekst på siden har en mikrofon: tryk på 🎤, tal dansk, og tryk på ■ for at stoppe. Den bruger browserens egen talegenkendelse (Chrome, Edge eller Safari; kræver https eller localhost), og browseren kan sende lyden til sin producent. Teksten sættes ind, hvor markøren står, og dikteringen stopper af sig selv, når feltet sendes, ændres eller skjules. Afviser browseren mikrofonen, vises en kort forklaring.
- Siden genindlæser sig selv, når `webview.py` ændres (den venter, hvis du skriver eller har
  ugemte indstillinger), og bliver på den fane, du var på.
- `ORCH_WEB=0` slår siden fra, `ORCH_WEB_PORT` ændrer porten, og `ORCH_WEB_HOST=127.0.0.1`
  skjuler den for hjemmenetværket (brug sammen med `tailscale serve`).
- Den læser `.orch/logs/orchestrator.log` (en kopi af konsollen), `.orch/QUESTION.json`,
  `.orch/RUN.json` og `.orch/STOPPED.json` (hvorfor og hvornår den sidste kørsel stoppede).
