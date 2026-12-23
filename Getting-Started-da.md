[English](Getting-Started)

# Kom i gang

## 1. Skriv en målfil

Læg en målfil i dit projekt, fx `mål.md` (navnet er frit). Den siger, hvad projektet skal
kunne, de faste rammer, mappestrukturen, de grove faser og hvordan tingene kan testes.
Se [Skriv en målfil](Writing-a-Goal-File-da).

## 2. Opret projektet

```powershell
python orchestrator.py init C:\path\to\project --goal-file C:\path\to\project\mål.md
```

Det laver `C:\path\to\project\.orch\` med målet og en tom plan. Har du allerede lavet nogle
milepæle uden orchestratoren, så tilføj `--offset N`, så nummereringen fortsætter (M3, M4 …).

## 3. Start

```powershell
python orchestrator.py run C:\path\to\project
```

`run` skriver links til [websiden](Web-View-da) (et af dem indeholder den hemmelige nøgle – åbn
det én gang på telefonen). Planlæggeren foreslår derefter den første milepæl.

## 4. Godkend milepælen

Du ser milepælens 2–8 opgaver: en prompt, de filer hver opgave må røre, en testkommando og et
"færdig når". Opgaver mærket ☁ kører på [cloud-workeren](Cloud-Worker-and-Reviews-da).

- **ja** – gå i gang
- **stop** – stop for nu
- **alt andet** – dine rettelser; planlæggeren planlægger igen med dem
  (fx "del T3 i to" eller "M1.T2 lokalt")

Du kan svare i terminalen eller med knapperne på websiden.

![Plan-fanen på en telefon](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-plan-tasks.png)

## 5. Lad den arbejde

For hver opgave starter orchestratoren en worker med en tom kontekst, venter, kører selv
opgavens test, reviewer nye tests, tjekker for snyd og committer. Når milepælen er færdig,
reviewer den hele diffen, skriver et afsnit i `analyse.md` og det ændrede i `HANDOVER.md`, og
spørger, før den planlægger næste milepæl. Detaljer: [Sådan virker det](How-It-Works-da).

Følg med på [websiden](Web-View-da) eller i terminalen ([Live-visning og overvågning](Live-View-and-Monitoring-da)).
Sæt [push-beskeder](Push-Notifications-da) op, så telefonen siger til, når den har brug for dig.

## 6. Stop og fortsæt

```powershell
python orchestrator.py pause C:\path\to\project
```

Den gør den aktuelle opgave færdig, committer og stopper (findes også som **⏸ Pause** på
websiden). Ctrl+C stopper med det samme; et forsøg, der afbrydes sådan, tæller ikke. Under alle
omstændigheder fortsætter `run`, hvor den slap – al tilstand ligger i `.orch\plan.json`.

## Filer orchestratoren skriver i dit projekt

```
<project>/
├── HANDOVER.md          # status for the next milestone (planner)
├── analyse.md           # documentation per milestone (planner)
└── .orch/
    ├── plan.json        # milestones, tasks, status, attempts
    ├── settings.json    # web-page settings (not in git)
    ├── push.json        # push choices (not in git)
    ├── USER_NOTE.txt    # standing instructions from the web view (not in git)
    ├── RUN.json         # is it running? (not in git)
    ├── RUN.lock         # one run at a time per project (not in git)
    ├── QUESTION.json    # pending question (not in git)
    ├── WISHES.json      # feature wishes from you (not in git)
    ├── NOTICES.json     # vigtige beskeder vist på websiden
    └── logs/            # prompts, replies, tests, reviews, costs (not in git)
```
