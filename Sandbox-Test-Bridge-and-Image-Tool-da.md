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
- Hovedvinduet viser `⇄ worker bad om testkørsel uden sandkasse (#1)`.
- Højst `ORCH_BRIDGE_MAX_RUNS` (20) kørsler pr. forsøg. Hjælpescriptet venter
  `ORCH_BRIDGE_WAIT_S` (540 s); tager testen længere tid, afslutter det med kode 3 og skriver en
  `--vent`-kommando, der henter resultatet.
- Består testen, bliver test-reviewet kørt med det samme, mens workeren stadig er på opgaven;
  finder det vigtige problemer, afslutter hjælpescriptet med kode 4 og skriver dem, så workeren
  kan rette testen og køre igen.
- Fejler en kørsel via broen, kan en cloud-model tilføje sit gæt på årsagen
  ([reviews af fejlede tests](Cloud-Worker-and-Reviews-da)).
- Logs: `.orch\logs\<task>-<attempt>.bridge<N>.txt`.
- **Genbrug som sluttest.** Bestod workerens sidste kørsel via broen, og er intet i projektet
  ændret siden (samme HEAD og samme ændrede filer, bortset fra `.orch/logs`), genbruger
  orchestratorens sluttest den kørsel i stedet for at køre testen igen. En opgave, der har fejlet
  før, får stadig sin ekstra kørsel. Slås fra med `ORCH_TEST_REUSE=0`.

> **Midlertidige mapper** i projektets kode skal ligge under `.tmp\` (lavet med
> `os.makedirs`), ikke `tempfile.mkdtemp`, som laver en låst mappe, sandkassen ikke kan bruge.

## Billedværktøj: beskriv skærmbilleder

Worker-modellerne (Qwen, DeepSeek) kan ikke se billeder. Derfor kan workeren køre:

```powershell
python .orch\logs\bridge\se_billede.py <image-file> "<question>"
```

fx på et skærmbillede fra en test. Orchestratoren sender billedet til en lille vision-model og
returnerer en tekstbeskrivelse: al tekst ordret, layout og farver, og om billedet ser sort, tomt
eller forkert ud.

| | |
|---|---|
| Model | `qwen2.5vl:7b` i Ollama (5,3 GB). Skift med `ORCH_VISION_MODEL`. |
| Cloud-opgaver | Kører på GPU'en, ca. 4–15 s pr. billede. |
| Lokale opgaver | Kører på CPU'en (ca. 1,5–2 min pr. billede), så den lokale worker-model kan blive på GPU'en og ikke skal læse sin prompt igen bagefter. |
| Grænser | Kun filer inde i projektet; højst `ORCH_VISION_MAX` (15) billeder pr. forsøg. |
| Loglinje | `👁 billede <file> beskrevet af … (GPU/CPU, N s)` |

Billedmodellen bruges kun af billedværktøjet; den står ikke som planlægger eller worker på modellisterne.

Beskrivelsen kan tage fejl i detaljer. Testen afgør stadig, om opgaven bestod.
