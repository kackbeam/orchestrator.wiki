[English](Reverse-Engineering)

# Reverse engineering

Vælg ét eller flere programmer, skriv, hvad du vil vide, og få et projekt, som orchestratoren kan analysere.
Programmerne bliver kun læst. De bliver aldrig startet, installeret eller ændret.

## Fra websiden

1. Åbn projektvælgeren, og tryk **🔬 Reverse engineer et program**, eller tryk **Vælg et program** på kortet øverst på Orchestrator-fanen.
   Arket er delt op i afsnit: **📦 Programmet**, **❓ Dit spørgsmål**, **📁 Hvor projektet skal ligge**, **🧠 Modeller og regler** og **🧰 Værktøjer**.
2. Tryk **📂 Browse**, og vælg én eller flere filer (op til 20). På selve pc'en åbner Windows' eget filvindue, hvor Ctrl+klik markerer flere filer; fra en anden enhed (telefon, Tailscale) står der **📂 På pc'en**, og en filbrowser åbner i selve siden. Den viser kun mapper og programfiler (exe, dll, msi, apk, jar, zip, 7z, rar, cab, so, adf …), udelader skjulte og systemmapper og har genveje til Skrivebord, Overførsler, Dokumenter og drevne. I sidens filbrowser markerer Ctrl+klik flere filer (på en trykskærm: tryk på ikonet), også på tværs af mapper. Du kan stadig skrive stierne, én pr. linje.
   Fra en anden enhed vælger knappen ved siden af én eller flere filer fra enhedens eget lager: **📱 Vælg fra telefonen** på en telefon eller **💻 Vælg fra denne computer** på en computer. Filerne sendes i stykker på 4 MB med statuslinje og **Annuller**, én efter én; et tabt stykke sendes igen, så et kort udfald eller en låst skærm ikke koster hele filen. Det er alt eller intet: annullerer du eller fejler det, fjernes de filer, der allerede er sendt, også. De ligger i `re-uploads\` i orchestrator-mappen og slettes, når projektet har fået sin egen kopi; rester på over et døgn ryddes, næste gang du sender en fil.
3. Skriv dit spørgsmål. Et præcist spørgsmål giver et bedre og billigere svar end "hvordan virker det".
4. Under **Arbejdsmappe** vælger du, hvor analyseprojektet lægges; hver analyse får sin egen undermappe i den. Lad feltet stå tomt for at lægge det ved siden af orchestratoren. Skriv en hel sti, eller tryk **📂 Browse** for at vælge en mappe: Windows' eget vindue på selve pc'en, eller sidens egen filbrowser fra en anden enhed, hvor du går til mappen og trykker **✔ Vælg denne mappe**. I sidens filbrowser åbner **➕ Ny mappe** et felt, hvor du skriver et navn og trykker **Opret**; mappen bliver oprettet og åbnet. Mapper, du har brugt før, foreslås. Findes mappen ikke, bliver den oprettet, og den må ikke ligge inde i et projekt.
5. Under **Planlægger** vælger du, hvilken planlægger der starter analysen: DeepSeek, Claude (Opus, Sonnet eller Haiku), en NVIDIA-model, en Gemini-model, en OpenCode Go-model eller en lokal model (du kan vælge hvilken). Under **Worker** vælger du den worker, der løser opgaverne: DeepSeek Flash, Claude (Opus eller Haiku), en NVIDIA-model, en Gemini-model, en OpenCode Go-model eller en lokal model. Begge kan skiftes senere under ⚙ → Kørsel. Er **Brug kun den lokale model** sat, viser begge lister kun lokale modeller, fordi intet må sendes til skyen, og snyd-vagten spørger dig hver gang i stedet for at spørge Claude. Siden husker dine valg. Hver model på listerne viser, hvor mange tokens den kan rumme (fx 64k, 256k eller 1M), og sin fart fra den seneste hastighedstest (⚡), når den er testet. Til workeren viser hver model også sin gennemsnitskarakter på tværs af alle
projekter (⭐ gennemsnit og antal milepæle i parentes), når den har en. En lokal planlægger får altid 64k.
6. Under **Ekstra regler til workeren (valgfrit)** kan du skrive dine egne regler til workeren, højst 4000 tegn. De sættes ind i hver opgave sammen med workerens faste regler, som står lige under feltet. Reglerne gemmes i det nye projekt som `worker_extra_rules`, så du kan rette dem senere på Orchestrator-fanen; de beholdes også, når **Brug kun den lokale model** er sat. Siden husker, hvad du skrev.
7. Tryk **🔬 Gør klar til analyse**. Det kører i baggrunden, ét job ad gangen.
8. Tryk **▶ Start analysen**, og godkend planen som normalt.

Svaret ender i `findings\svar.md` i det nye projekt.

## Filtyper og værktøjer

| Fil | Hvad der sker |
|---|---|
| msi, zip, 7z, rar, cab, NSIS-installationsfiler | Pakkes ud med 7-Zip, og derefter vælges hovedprogrammet |
| C# (.NET) og Unity-spil | Oversættes til kildekode med ILSpy |
| apk og jar | Oversættes til kildekode med jadx |
| Andre exe, dll, so (maskinkode) | Analyseres med Ghidra |
| Amiga-disk (.adf) | Læses af `amiga.py`: programmerne på disken laves om til ELF og analyseres med Ghidra (de 8 største; en disk med kun data springes over) |
| Amiga-program (hunk-fil) | Laves om til ELF af `amiga.py` og analyseres med Ghidra |

Filerne i ét projekt skal være af samme slags: maskinkode (Ghidra) eller filer, der
oversættes til kildekode; en blanding afvises. De deler spørgsmålet og bliver til ét projekt.
Maskinkodeprogrammerne får hver deres facts, og en påstand i rapporten angiver sit program
med `"program"` (i et projekt med ét program kan navnet udelades); kildekoden får en mappe
pr. program i `work\source`. Amiga-hardware-registre får deres normale navne, og steder,
programmet selv peger på, bliver til funktioner i Ghidra.

Når Ghidra importerer et maskinkodeprogram, oversætter den også hver funktion, op til 20
minutter; resten oversættes, når der spørges efter det. Hver funktions kode gemmes i
`work\code\<program>\0x<adresse>.c`, med dem, der kalder den, dens kald, imports, tekster og
konstanter øverst, og listerne `_functions.txt` og `_strings.txt` ved siden af. Et opslag i
en funktion læser så denne mappe, så Ghidra kun starter for en funktion uden gemt kode.

REA giver et ekstra overblik, når det er installeret. Inno Setup-installationsfiler kan ikke pakkes ud: vælg
selve programfilen. I en msi udelades filer over 20 MB uden kode (lyd, grafik).

## Manglende værktøjer

Et manglende værktøj har en **⬇ Hent**-knap. Værktøjer kommer kun fra en fast liste:

| Værktøj | Kilde |
|---|---|
| ILSpy, jadx, Ghidra | Projektets udgivelser på GitHub, kontrolleret mod den offentliggjorte SHA-256 |
| 7-Zip, Java 21 | winget |
| REA | npm (kræver Node.js) |

Workeren kan ikke selv installere noget.

## Craft Anything til workeren

Når [Craft Anything](https://github.com/storytold/craft-anything) er installeret, og
`ORCH_CRAFT_ANYTHING=1`, får workeren også 13 af dets læseværktøjer til færdige programmer
(exe, dll, apk, arkiver). `craft_proxy.py` lader kun de værktøjer slippe igennem, og kun for
filer i projektmappen; en MCP-server kører uden for workerens sandkasse, så filtret er det,
der holder den til at læse. Værktøjerne virker med dsh og Claude, ikke Hermes, og lægger ca.
4.300 tokens til hvert modelkald. Fra som standard; til i nye reverse engineering-projekter,
men ikke for Amiga-programmer, fordi det ikke kan læse 68000-kode (`craft_anything` i
indstillingerne). Skift det under **Craft Anything til workeren** på Orchestrator-fanen.

## Kommandolinje

```powershell
python reverse.py tools
python reverse.py install jadx
python reverse.py create "C:\path\to\program.exe" "How is the checksum calculated?" --name my-analysis
python reverse.py create "C:\path\to\a.exe" "C:\path\to\b.dll" "What do they do?" --name my-analysis
```

`create` tager én eller flere filer (op til 20); de bliver til ét projekt med ét spørgsmål og skal være af samme slags. Amiga-disketter (.adf) og Amiga-programmer virker også. `--planner` vælger planlæggeren, der starter analysen: `deepseek`, `claude` (med `:opus`, `:sonnet` eller `:haiku`), `nvidia` (med `:model`), `gemini` (med `:model`), `opencode` (med `:model`) eller `local` (med en valgfri `:model`). `--worker` vælger workeren, der løser opgaverne: `deepseek`, `claude` (med `:opus` eller `:haiku`; standard `opus`), `nvidia:model`, `gemini:model`, `opencode:model` eller `local` (med en valgfri `:model`). `--rules` giver dine egne regler til workeren (højst 4000 tegn), gemt som `worker_extra_rules` i det nye projekt. `--local` bruger kun den lokale model og vinder over `--planner` og `--worker` (en lokal model valgt med `--planner local:model` eller `--worker local:model` beholdes).

## Sådan tjekkes svarene

Hver påstand i en rapport skal pege på et bevis, og `tests\check_report.py` tjekker, at beviset
findes i programmet: en linje i den oversatte kildekode eller en konstant, tekst,
import eller et kald, som Ghidra har fundet i funktionen. I et projekt med flere
maskinkodeprogrammer angiver påstanden sit program med `"program"`, og beviset tjekkes i det
programs facts. Med flere kildekodeprogrammer indeholder filstien i påstanden programmets
mappe i `work\source`. I C# og Java skal det citerede komme
fra den metode, påstanden nævner; variabel- og klasselinjer må citeres frit. Det kan ikke afgøre, om selve forklaringen er rigtig.

I et nyt projekt er rapport-reviewet også slået til: når testen består, sammenligner revieweren
rapporten og de metoder, den nævner, med koden, og fund, der modsiger koden, går til workeren
én gang. Det virker kun, når programmet har kildekode (fx C# og Java); for maskinkode findes
ingen kildekode at holde rapporten op imod, så det springes over, og kørslen siger det ved
start. Slå det fra under ⚙ → Kontrol → **Review af rapporter** (`ORCH_REVIEW_REPORTS=0`);
det er også fra, når **Brug kun den lokale model** er sat. Se
[Rapport-review](Cloud-Worker-and-Reviews-da#rapport-review).

## Godt at vide

- **Test-review:** et nyt reverse engineering-projekt starter med test- og rapport-review slået til (rapport-review dog ikke med **Brug kun den lokale model**); se [Test-review](Cloud-Worker-and-Reviews-da#test-review) og [Rapport-review](Cloud-Worker-and-Reviews-da#rapport-review).
- **Workeren får reglerne:** i et nyt reverse engineering-projekt får workeren projektets regler og rapportformatet i fuld længde i et afsnit for sig, så de ikke skæres af målets begyndelse.
- **Flere maskinkodeprogrammer:** `tools\ghidra.py` tager `--program NAVN` (standard: det første program).
- **I Log, Live og statuskortet:** et opslag i Ghidra vises som 🐉 ghidra med kommandoens argumenter (fx decompile 0x401a20), og læsning af REA's overblik som 🧬 rea. Når der ikke er et værktøjskald at vise, siger statuskortet *Slår op i Ghidra* eller *Læser REA's overblik*.
- **Sky:** dele af den oversatte kode sendes til den valgte planlægger i skyen (DeepSeek, Claude, NVIDIA, Gemini eller OpenCode Go), medmindre du sætter kryds i **Brug kun den lokale model**.
- **Licens:** tjek, at du må analysere programmet, og del ikke oversat kode, du ikke har ret til at dele.
- **Grænser:** pakkede, beskyttede eller meget store programmer tager længere tid og giver mere usikre svar.
