[English](Reverse-Engineering)

# Reverse engineering

Vælg et program, skriv, hvad du vil vide, og få et projekt, som orchestratoren kan analysere.
Programmet bliver kun læst. Det bliver aldrig startet, installeret eller ændret.

## Fra websiden

1. Åbn projektvælgeren, og tryk **🔬 Reverse engineer et program**, eller tryk **Vælg et program** på kortet øverst på Orchestrator-fanen.
   Arket er delt op i afsnit: **📦 Programmet**, **❓ Dit spørgsmål**, **📁 Hvor projektet skal ligge**, **🧠 Modeller og regler** og **🧰 Værktøjer**.
2. Tryk **📂 Browse**, og vælg filen. På selve pc'en åbner Windows' eget filvindue; fra en anden enhed (telefon, Tailscale) står der **📂 På pc'en**, og en filbrowser åbner i selve siden. Den viser kun mapper og programfiler (exe, dll, msi, apk, jar, zip, 7z, rar, cab, so), udelader skjulte og systemmapper og har genveje til Skrivebord, Overførsler, Dokumenter og drevne. Du kan stadig skrive stien.
   Fra en anden enhed vælger knappen ved siden af en fil fra enhedens eget lager: **📱 Vælg fra telefonen** på en telefon eller **💻 Vælg fra denne computer** på en computer. Filen sendes i stykker på 4 MB med statuslinje og **Annuller**; et tabt stykke sendes igen, så et kort udfald eller en låst skærm ikke koster hele filen. Den ligger i `re-uploads\` i orchestrator-mappen og slettes, når projektet har fået sin egen kopi; rester på over et døgn ryddes, næste gang du sender en fil.
3. Skriv dit spørgsmål. Et præcist spørgsmål giver et bedre og billigere svar end "hvordan virker det".
4. Under **Arbejdsmappe** vælger du, hvor analyseprojektet lægges; hver analyse får sin egen undermappe i den. Lad feltet stå tomt for at lægge det ved siden af orchestratoren. Skriv en hel sti, eller tryk **📂 Browse** for at vælge en mappe: Windows' eget vindue på selve pc'en, eller sidens egen filbrowser fra en anden enhed, hvor du går til mappen og trykker **✔ Vælg denne mappe**. I sidens filbrowser åbner **➕ Ny mappe** et felt, hvor du skriver et navn og trykker **Opret**; mappen bliver oprettet og åbnet. Mapper, du har brugt før, foreslås. Findes mappen ikke, bliver den oprettet, og den må ikke ligge inde i et projekt.
5. Under **Planlægger** vælger du, hvilken planlægger der starter analysen: DeepSeek, Claude (Opus, Sonnet eller Haiku), en NVIDIA-model eller en lokal model (du kan vælge hvilken). Under **Worker** vælger du den worker, der løser opgaverne: DeepSeek Flash, Claude (Opus eller Haiku), en NVIDIA-model eller en lokal model. Begge kan skiftes senere under ⚙ → Kørsel. Er **Brug kun den lokale model** sat, viser begge lister kun lokale modeller, fordi intet må sendes til skyen. Siden husker dine valg. Hver model på listerne viser, hvor mange tokens den kan rumme (fx 64k, 256k eller 1M), og sin fart fra den seneste hastighedstest (⚡), når den er testet. Til workeren viser hver model også sin gennemsnitskarakter på tværs af alle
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

## Kommandolinje

```powershell
python reverse.py tools
python reverse.py install jadx
python reverse.py create "C:\path\to\program.exe" "How is the checksum calculated?" --name my-analysis
```

`--planner` vælger planlæggeren, der starter analysen: `deepseek`, `claude` (med `:opus`, `:sonnet` eller `:haiku`), `nvidia` (med `:model`) eller `local` (med en valgfri `:model`). `--worker` vælger workeren, der løser opgaverne: `deepseek`, `claude` (med `:opus` eller `:haiku`; standard `opus`), `nvidia:model` eller `local` (med en valgfri `:model`). `--rules` giver dine egne regler til workeren (højst 4000 tegn), gemt som `worker_extra_rules` i det nye projekt. `--local` bruger kun den lokale model og vinder over `--planner` og `--worker` (en lokal model valgt med `--planner local:model` eller `--worker local:model` beholdes).

## Sådan tjekkes svarene

Hver påstand i en rapport skal pege på et bevis, og `tests\check_report.py` tjekker, at beviset
findes i programmet: en linje i den oversatte kildekode eller en konstant, tekst,
import eller et kald, som Ghidra har fundet i funktionen. I C# og Java skal det citerede komme
fra den metode, påstanden nævner; variabel- og klasselinjer må citeres frit. Det kan ikke afgøre, om selve forklaringen er rigtig.

I et nyt projekt er rapport-reviewet også slået til: når testen består, sammenligner revieweren
rapporten og de metoder, den nævner, med koden, og fund, der modsiger koden, går til workeren
én gang. Slå det fra under ⚙ → Kontrol → **Review af rapporter** (`ORCH_REVIEW_REPORTS=0`);
det er også fra, når **Brug kun den lokale model** er sat. Se
[Rapport-review](Cloud-Worker-and-Reviews-da#rapport-review).

## Godt at vide

- **Test-review:** et nyt reverse engineering-projekt starter med test- og rapport-review slået til (rapport-review dog ikke med **Brug kun den lokale model**); se [Test-review](Cloud-Worker-and-Reviews-da#test-review) og [Rapport-review](Cloud-Worker-and-Reviews-da#rapport-review).
- **I Log, Live og statuskortet:** et opslag i Ghidra vises som 🐉 ghidra med kommandoens argumenter (fx decompile 0x401a20), og læsning af REA's overblik som 🧬 rea. Når der ikke er et værktøjskald at vise, siger statuskortet *Slår op i Ghidra* eller *Læser REA's overblik*.
- **Sky:** dele af den oversatte kode sendes til den valgte planlægger i skyen (DeepSeek, Claude eller NVIDIA), medmindre du sætter kryds i **Brug kun den lokale model**.
- **Licens:** tjek, at du må analysere programmet, og del ikke oversat kode, du ikke har ret til at dele.
- **Grænser:** pakkede, beskyttede eller meget store programmer tager længere tid og giver mere usikre svar.
