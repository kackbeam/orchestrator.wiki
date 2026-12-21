[English](Home)

# Orchestrator-wiki

**Orchestrator** er en "slavepisker" til AI-kodeagenter. Du skriver et mål for et projekt;
orchestratoren deler det op i milepæle og små opgaver, giver hver opgave til en kodeagent
med en frisk, tom kontekst, kører selv opgavens test, committer når testen består, og
spørger dig ved hver milepæl. Den er bygget til at køre i timevis uden opsyn – om natten, på en
lokal model (Ollama), i skyen (DeepSeek) eller en blanding – mens du følger med fra telefonen.

![Websiden på en computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-plan.png)

> Programmets brugerflade og den fulde manual (`BRUG.md`) er på dansk. Denne wiki findes på
> engelsk og dansk. Korte oversigter: [README (English)](https://github.com/kackbeam/orchestrator/blob/main/README.md) ·
> [README (dansk)](https://github.com/kackbeam/orchestrator/blob/main/README.da.md).

## Start her

| Side | Hvad du finder |
|---|---|
| [Installation](Installation-da) | Krav, opsætning af worker og planlægger, API-nøgler |
| [Kom i gang](Getting-Started-da) | Dit første projekt, fra målfil til den første godkendte milepæl |
| [Skriv en målfil](Writing-a-Goal-File-da) | Sådan skriver du et mål, planlæggeren kan lave gode milepæle ud fra |
| [Sådan virker det](How-It-Works-da) | Planlægningsløkken, nye forsøg, eskalering og alt det, der sker mellem opgaverne |
| [Kommandoer](Commands-da) | Alle kommandoer og flag |

## Til daglig brug

| Side | Hvad du finder |
|---|---|
| [Websiden](Web-View-da) | Log, Live, Plan, Indstillinger, svar på spørgsmål, flere projekter |
| [Fjernadgang med Tailscale](Remote-Access-with-Tailscale-da) | Websiden fra telefonen hvor som helst, også sammen med en anden VPN som Mullvad |
| [Push-beskeder](Push-Notifications-da) | Opsætning af ntfy, hvilke hændelser der sender besked, stille timer |
| [Live-visning og overvågning](Live-View-and-Monitoring-da) | Se modellen tænke og skrive, i terminalen og i browseren |
| [Modeltest](Model-Test-da) | Giv planlægger- og worker-modeller point på de samme opgaver og sammenlign dem på en resultattavle |
| [Reverse engineering](Reverse-Engineering-da) | Lav en programfil om til et analyseprojekt, med værktøjer der hentes ved behov, og beviserne tjekket |

## Under motorhjelmen

| Side | Hvad du finder |
|---|---|
| [Cloud-worker og reviews](Cloud-Worker-and-Reviews-da) | Hvornår cloud-workeren tager over, kun sky, test- og milepæls-reviews, pris |
| [Sikkerhed og snydevagten](Safety-and-the-Cheat-Guard-da) | Hvorfor modellen ikke kan snyde sig til en bestået test, og hvad der får orchestratoren til at stoppe og spørge |
| [Sandkasse, testbro og billedværktøj](Sandbox-Test-Bridge-and-Image-Tool-da) | Hvad workeren må køre, og hvordan den får browsertests og skærmbilleder |
| [Konfiguration](Configuration-da) | Alle miljøvariabler og indstillinger på websiden |
| [Fejlfinding](Troubleshooting-da) | Almindelige problemer og hvad du gør |

## Idéen i ét billede

```mermaid
flowchart LR
    G[Målfil] --> P[Planlægger<br/>kender målet,<br/>skriver ingen kode]
    P -->|én milepæl| Y{Du godkender}
    Y --> W[Worker<br/>én lille opgave,<br/>tom kontekst]
    W --> T[Orchestratoren kører<br/>opgavens test]
    T -->|bestået| C[Review + commit]
    T -->|fejlet| W
    C -->|milepæl færdig| P
```

Modellen afgør aldrig selv, om en opgave er færdig – det gør testen, og orchestratoren kører den.
