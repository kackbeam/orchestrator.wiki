[English](Sandbox-Test-Bridge-and-Image-Tool)

# Sandkasse, testbro og billedværktøj

## Sandkassen

dsh-workere kører i en sandkasse (`workspace-write`). De kan læse og rette i projektet og køre
almindelige kommandoer, men browsere (Edge/Chrome, også headless), emulatorer og programmer med
et vindue kan ikke starte, og visse skrivninger i systemet (fx Windows-registreringsdatabasen)
bliver afvist. De tests, orchestratoren selv kører, er **ikke** i sandkassen.

## Testbro: kør opgavens test uden for sandkassen

Så workeren alligevel kan tjekke sit arbejde med fx en browsertest, kan den bede orchestratoren
om at køre **opgavens egen test** uden for sandkassen, mens den arbejder:

```powershell
python .orch\logs\bridge\koer_test.py
```

- Kun den testkommando, planlæggeren skrev, bliver kørt. Workeren kan ikke sende andre
  kommandoer igennem. Med `ORCH_TEST_ALLOW` sat (fx `python,node`) afvises en test, der starter
  et andet program; tom = alle programmer tilladt.
- Hovedvinduet viser `⇄ worker bad om testkørsel uden sandkasse (#1)` og at workeren venter på
  testresultatet, op til 30 min. Mens den venter, siger livstegnet i loggen, hvor længe:
  `worker arbejder ... 12 min · venter på testresultat · 2 min af op til 30 min`, og
  `venter på review af testen · 2 min`, mens testen reviewes.
- Højst `ORCH_BRIDGE_MAX_RUNS` (20) kørsler pr. forsøg. Hjælpescriptet venter
  `ORCH_BRIDGE_WAIT_S` (540 s); tager testen længere tid, afslutter det med kode 3 og skriver en
  `--vent`-kommando, der henter resultatet.
- Hjælpescriptet giver livstegn, mens det venter. Er workeren holdt op med at vente på den
  kørende test (hjælpescriptet blev stoppet eller gav op), og beder den om en ny, stoppes den
  gamle, så den nye ikke venter bag den; er intet i projektet ændret siden den startede, svarer
  den kørende test i stedet på den nye bestilling. Uden en ny bestilling kører testen færdig, så
  svaret stadig kan hentes med `--vent`.
- Består testen, bliver test-reviewet kørt med det samme, mens workeren stadig er på opgaven;
  finder det vigtige problemer, afslutter hjælpescriptet med kode 4 og skriver dem, så workeren
  kan rette testen og køre igen.
- Fejler en kørsel via broen, kan en cloud-model tilføje sit gæt på årsagen
  ([reviews af fejlede tests](Cloud-Worker-and-Reviews-da)).
- Logs: `.orch\logs\<task>-<attempt>.bridge<N>.txt`.
- **Genbrug som sluttest.** Bestod workerens sidste kørsel via broen, og er intet i projektet
  ændret siden (samme HEAD og samme ændrede filer, bortset fra `.orch/logs`), genbruger
  orchestratorens sluttest den kørsel i stedet for at køre testen igen. Er filer ændret, mens
  testen kørte, og har workeren gjort andet end at læse, vente eller bede om testen imens,
  genbruges kørslen ikke: workeren kan have rettet det, testen allerede havde brugt. Filer,
  testen selv skriver, mens workeren venter, koster ingen ekstra kørsel. En opgave, der har fejlet
  før, får stadig sin ekstra kørsel. Slås fra med `ORCH_TEST_REUSE=0`.

> **Midlertidige mapper** i projektets kode skal ligge under `.tmp\` (lavet med
> `os.makedirs`), ikke `tempfile.mkdtemp`, som laver en låst mappe, sandkassen ikke kan bruge.

## Billedværktøj: beskriv skærmbilleder og video

Worker-modellerne (Qwen, DeepSeek) kan ikke se billeder. Derfor kan workeren køre:

```powershell
python .orch\logs\bridge\se_billede.py <fil> "<spørgsmål>"
```

fx på et skærmbillede eller en video fra en test. Orchestratoren sender billedet – eller en
video som enkeltbilleder – til en vision-model og returnerer en tekstbeskrivelse: al tekst
ordret, layout og farver, om billedet ser sort, tomt eller forkert ud, og for en video hvad
der sker og ændrer sig over tid (lyden kan den ikke høre).

| | |
|---|---|
| Model | Vælges på Orchestrator-fanen under **👁 Billeder og video** (for alle projekter, fra næste opslag): Qwen4 35B (`qwen4-35b-64k`, standard) eller Qwen 2.5 VL 7B (`qwen2.5vl:7b`). `ORCH_VISION_MODEL` overstyrer valget. En model, Ollama ikke har hentet, kan ikke vælges. |
| Lille model | Qwen 2.5 VL 7B er lille nok til at ligge ved siden af workerens model: den kører på grafikkortet, når det er frit, ellers på CPU'en; med cloud-workeren og ingen indlæst Strata-model holder den grafikkortet frit til workeren. |
| Allerede indlæst | Har Ollama allerede en Qwen4-variant (fx workerens egen), svarer den som den er. |
| Strata | Er ingen Qwen4 indlæst, og har Strata grafikkortet, slipper Strata det mens modellen svarer og starter igen bagefter. Skriver Strata stadig, siger værktøjet, at modellen ikke kan indlæses nu, og at du skal prøve igen om lidt. |
| Video | mp4, webm, mov, avi og mkv læses som `ORCH_VIDEO_FRAMES` (8) enkeltbilleder fordelt over videoen, første og sidste med, uden lyd. Kræver OpenCV (`pip install opencv-python-headless`). |
| Grænser | Kun filer inde i projektet; et billede højst 25 MB og en video højst 500 MB; højst `ORCH_VISION_MAX` (15) filer pr. forsøg. |
| Loglinje | `👁 billede <file> beskrevet af <model> (N s) #<id>` (eller `video` i stedet for `billede`); id'et navngiver den gemte kopi |
| Gemt kopi | En kopi af det, modellen så, gemmes i `.orch/logs/vision` (de nyeste 200 pr. projekt) med spørgsmål og svar, så den bliver, når projektets fil overskrives eller slettes. Tryk på 👁-linjen i Log-fanen for at se den. En ældre linje har ingen kopi og viser projektets fil, som den ser ud nu. |

En model, der kun læser billeder (`qwen2.5vl:7b`), står ikke som planlægger eller worker på modellisterne.

Beskrivelsen kan tage fejl i detaljer. Testen afgør stadig, om opgaven bestod.
