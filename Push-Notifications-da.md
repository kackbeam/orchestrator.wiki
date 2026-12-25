[English](Push-Notifications)

# Push-beskeder

Orchestratoren kan sende en besked til din telefon via [ntfy](https://ntfy.sh), når den har brug for dig.

## Opsætning

1. Kør `python orchestrator.py notify`. Den laver `notify.txt` med et tilfældigt emne.
2. Installer **ntfy**-appen på telefonen, tryk **+** og abonnér på emnet.
3. Kør `python orchestrator.py notify` igen: der kommer en testbesked.

I stedet for filen kan du sætte `ORCH_NTFY` til et emne eller en fuld adresse på din egen
ntfy-server. Slet `notify.txt` for at slå beskederne fra.

**Emnet er hemmeligt:** alle, der kender navnet, kan læse beskederne. Derfor indeholder de kun
projektmappens navn, opgavens id og en kort årsag – aldrig kode eller testoutput.

## Hvad der sender besked

| Hændelse | Standard |
|---|---|
| Et spørgsmål venter på dig (godkend milepæl, mistænkelig ændring, fastlåst opgave …) | til |
| Fejl (nedbrud, Ollama nede, workerfejl) | til |
| En milepæl eller hele kørslen er færdig | til |
| En opgave har kørt længere end `ORCH_NOTIFY_HOURS` (3) uden at bestå | til |
| Modellen ser ud til at gå i ring | til |
| Et ønske udsættes, så du skal vælge (det kan ikke lade sig gøre, eller der var ikke plads tre gange i træk) | til |
| Dagens DeepSeek-budget er brugt (én gang om dagen) | til |

Kan [websiden](Web-View-da) nås via Tailscale, åbner den, når du trykker på en besked.

## Svar direkte fra beskeden

Når et spørgsmål venter, er dets valg (fx *Ja* / *Commit*) knapper i beskeden – højst tre.
Hver knap har en engangskode, der kun findes, mens det spørgsmål venter; websidens nøgle er
aldrig med i beskeden. Det kræver en https-adresse til websiden (Tailscale eller `ORCH_WEB_URL`).

## Morgenrapport

Hver morgen på et tidspunkt, du vælger (standard 07:00), får du én besked med nattens resultat
for alle projekter: beståede og fejlede opgaver, pris i skyen og om noget venter på dig. Samme
opsummering er et kort øverst på websiden. Den sendes kun, når der er sket noget. Slå den til
eller fra og vælg tidspunkt under **⚙ → 🔔 Push-beskeder → Morgenrapport**.

## Push-indstillinger på websiden

Under **⚙ → 🔔 Push-beskeder** kan du slå hver hændelsestype til eller fra og sætte **stille
timer** (fx 22:00–07:00). I de stille timer holdes beskeder, der ikke haster, tilbage og sendes
bagefter som én opsummering ("🌙 Mens det var stille (n)"). Du kan lade de hastende komme
igennem eller holde alt tilbage. Kortet har også en testknap og viser de seneste beskeder med
deres status (sendt / holdt tilbage / slået fra / fejlet).

Valgene gemmes i `<project>/.orch/push.json` og læses ved hver besked, så de gælder med det
samme uden genstart.

## Der kommer ingen beskeder?

1. Tjek at ntfy.sh har dem: åbn `https://ntfy.sh/<topic>/json?poll=1&since=6h` i en browser.
2. Har serveren dem, men appen viser intet, er abonnementet gået i stå: fjern emnet i appen,
   tilføj det igen, og sæt ntfy's batteriforbrug til **Ubegrænset** i Android → Apps → ntfy →
   Batteri (nogle telefoner, fx OnePlus, lukker den ellers i baggrunden).
