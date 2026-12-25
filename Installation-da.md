[English](Installation)

# Installation

## Krav

| Kræves | Noter |
|---|---|
| **Windows 10/11** | Udviklet og testet på Windows med PowerShell. Det meste af koden er almindelig Python, men stier og hjælpescripts forudsætter Windows. |
| **Python 3.12+** | Kun standardbiblioteket – intet at `pip install` til selve orchestratoren. `--planner claude` (og Claude-analysen) kræver pakken `anthropic`: `pip install anthropic`. |
| **Git** i PATH | Hvert projekt skal være et git-repo (eller bliver det ved `init`). |
| **En worker** | DeepSeek Harness (`dsh`) med en `headless`-profil (standard), Hermes Agent (`hermes -z`), eller Claude Code (`claude`, Opus eller Haiku). |
| **En planlægger** | DeepSeek API (standard), NVIDIA NIM, Google Gemini, Claude eller en lokal model i Ollama. |

Valgfrit:
- [Ollama](https://ollama.com) – lokale worker-modeller og vision-modellen (Qwen4 35B), som [billedværktøjet](Sandbox-Test-Bridge-and-Image-Tool-da) bruger.
- `opencv-python-headless` – så [billedværktøjet](Sandbox-Test-Bridge-and-Image-Tool-da) kan læse video som enkeltbilleder.
- [Strata](https://github.com/Niko1221/Strata) – en hurtigere lokal worker (se [Strata som lokal worker](#strata-som-lokal-worker)).
- [ntfy](https://ntfy.sh) – [push-beskeder](Push-Notifications-da) på telefonen.
- [Tailscale](https://tailscale.com) – [nå websiden](Remote-Access-with-Tailscale-da) væk hjemmefra.
- [GitHub CLI](https://cli.github.com) (`gh`, logget ind med `gh auth login`) – til at tilføje et projekt fra et af dine egne GitHub-repositories fra websiden.
- Node.js – til `kontekst.mjs` (kontekstforbrug i den nyeste dsh-session).

## 1. Hent koden

```powershell
git clone https://github.com/kackbeam/orchestrator.git
cd orchestrator
```

## 2. Vælg en planlægger

Planlæggeren kender hele målet, planlægger én milepæl ad gangen og skriver dokumentationen.
Den retter aldrig i koden.

| Planlægger | Flag | Kræver | Noter |
|---|---|---|---|
| DeepSeek | `--planner deepseek` (standard) | `DEEPSEEK_API_KEY` | Bruger `deepseek-flash`; et planlægningskald koster som regel under en cent. Skift model med `ORCH_DEEPSEEK_MODEL`. |
| NVIDIA NIM | `--planner nvidia` | `NVIDIA_API_KEY` | Bruger som standard Nemotron 3.5 Super 120B; skift model med `ORCH_NVIDIA_PLANNER_MODEL`. Reviews bruger stadig DeepSeek. Et planlægningskald giver op efter 5 minutter, fordi NVIDIAs gratis endpoints kan hænge. |
| Google Gemini | `--planner gemini` | `GEMINI_API_KEY` | Bruger som standard Gemini 3.8 Flash; skift model med `ORCH_GEMINI_PLANNER_MODEL`. Den har en gratis kvote med loft pr. minut og pr. dag: ved minutgrænsen venter kaldet, så længe Google beder om, og ved dagens grænse fejler det. Reviews bruger stadig DeepSeek. |
| Claude | `--planner claude` | Claude Code CLI logget ind (abonnement), eller `ANTHROPIC_API_KEY` med kredit som reserve | Prøver Claude Code CLI først (på dit abonnement – den ser aldrig `ANTHROPIC_API_KEY`); fejler det, bruges API-nøglen. Du kan vælge modellen (`ORCH_CLAUDE_MODEL`) i planlægger-knappen øverst eller under ⚙: Opus, Sonnet eller Haiku, eller lade den stå på Claude Codes egen standard. API-kald viser deres pris efter hvert kald. |
| OpenCode Go | `--planner opencode` | `OPENCODE_GO_API_KEY` | Bruger `deepseek-v4.1-flash` som standard; skift model med `ORCH_OPENCODE_PLANNER_MODEL`. Et abonnement med loft pr. 5 timer, uge og måned; når loftet er nået, planlægger DeepSeek i stedet. Reviews bruger stadig DeepSeek. |
| Lokal | `--planner local` | Ollama | Gratis, men dårligere til at dele svært arbejde op. Model: `ORCH_LOCAL_MODEL`. |

```powershell
setx DEEPSEEK_API_KEY "your-key"

# Optional: NVIDIA NIM as the cloud worker instead of DeepSeek
# setx ORCH_CLOUD_PROVIDER nvidia
# setx NVIDIA_API_KEY "your-key"

# Optional: Google Gemini instead
# setx ORCH_CLOUD_PROVIDER gemini
# setx GEMINI_API_KEY "your-key"

# Optional: OpenCode Go instead
# setx ORCH_CLOUD_PROVIDER opencode
# setx OPENCODE_GO_API_KEY "your-key"
```

Åbn en ny terminal bagefter, så variablen kan ses.

Cloud-workeren kan køre på NVIDIA NIM i stedet for DeepSeek (`ORCH_CLOUD_PROVIDER=nvidia`,
nøgle i `NVIDIA_API_KEY`), på Google Gemini (`ORCH_CLOUD_PROVIDER=gemini`, nøgle i
`GEMINI_API_KEY`) eller på OpenCode Go (`ORCH_CLOUD_PROVIDER=opencode`, nøgle i
`OPENCODE_GO_API_KEY`); milepæls- og fejl-reviews bliver på DeepSeek, og planlæggeren kan også køre
på NVIDIA NIM (`--planner nvidia`), Gemini (`--planner gemini`) eller OpenCode Go
(`--planner opencode`). Se
[Cloud-worker og reviews](Cloud-Worker-and-Reviews-da).

> DeepSeek-*kontologin*, som dsh-appen bruger, virker ikke i headless-tilstand. Lav en
> separat API-nøgle på platform.deepseek.com til `DEEPSEEK_API_KEY`.

## 3. Sæt en worker op

### DeepSeek Harness (standard)

Orchestratoren kører:

```
dsh --profile headless --permission-mode workspace-write --approval-policy never -
```

med opgavens prompt på stdin – en ny session for hver opgave. Giv `headless`-profilen
(`%USERPROFILE%\.dsh\profiles\headless\cordis.patch.yml`) dine Ollama-modeller og en
standardmodel med stor kontekst (forfatteren bruger en Qwen-model med 256k kontekst). Fejler
komprimeringen for tænkemodeller med "no text summary content", så hæv dens `maxTokens` (16384 virker).

Ligger `dsh` ikke det sædvanlige sted, så sæt `DSH_CMD` til stien.

### Hermes Agent

```powershell
python orchestrator.py run <project> --worker hermes
```

Orchestratoren giver altid Hermes en model (Qwen4 35B · 64k som standard; `ORCH_HERMES_MODEL`
ændrer den) og navnet på Ollama-udbyderen fra Hermes' `config.yaml`, så Hermes ikke bruger sin
egen standardmodel, som kan ligge i skyen. Står der ingen lokal Ollama-udbyder i `config.yaml`,
vælger Hermes selv udbyder, og kørslen advarer; `ORCH_HERMES_PROVIDER` angiver en. I `-z`-tilstand
godkender Hermes selv alle kommandoer, og der er ingen live-visning (tokenforbruget vises, når
opgaven slutter).

### Claude Code som worker

Er `claude` (Claude Code) installeret, kan du vælge den som worker til alle opgaver: vælg
**🟠 Claude · Opus** eller **🟠 Claude · Haiku** i worker-knappen, sæt den under ⚙, eller brug
`--worker claude` (modellen med `ORCH_CLAUDE_WORKER_MODEL`, standard `opus`). Den kører på dit
Claude-abonnement uden API-pris. Med dsh-workeren kan Claude Code også tage over efter gentagne
fejl (standard efter 3, vælges under ⚙ eller med `ORCH_CLAUDE_ESCALATE_AFTER`). Se
[Sådan virker det](How-It-Works-da#claude-code-som-worker-til-alle-opgaver).

### Strata som lokal worker

[Strata](https://github.com/Niko1221/Strata) er en selvstændig modelserver, der kører Qwen4 35B cirka dobbelt så hurtigt som Ollama på et grafikkort med 16 GB. Installér Strata, og lad den hente modellen én gang (cirka 37 GB):

```powershell
strata launch --family qwen4-35b-a3b --model balanced --context 128k --vision off --port 8090 --set STRATA_Q4S_PCIE_TIER=0
```

Med dsh-workeren står **Strata Qwen4 35B · 128k** så på listen over lokale modeller under ⚙ (som worker og planlægger) og i modeltesten. Orchestratoren starter Strata, når en opgave skal bruge den, og frigiver først Ollamas modeller, for der er ikke plads til begge på kortet. Strata slipper kortet efter 10 minutter uden brug, eller så snart en model i Ollama skal bruges. Mens workeren kører på Strata, svarer Strata også på lokale test-reviews og på tips fra en lokal planlægger. Strata kan også være planlægger: den kører så med modellens egen kontekst (128k), og har workeren en anden Strata-model på grafikkortet, svarer den i stedet, og det står i loggen. Grafikkortet har kun én Strata-model ad gangen, så i planlægger-listen står en model, workeren bruger, grå med grunden, og vælger du en anden Strata-model som worker end planlæggerens, skifter planlæggeren med.

**Strata Glimmer 1.5 Abliterated · 128k** er en model mere, du kan tilføje: Muse Glimmer 1.5 30B, hvor afslagene er fjernet. Hent modellen og dens hjælpemodel (14,3 GB), og lad Strata installere dem med den motor, de skal bruge (556 MB); kommandoerne står i [README](https://github.com/kackbeam/orchestrator/blob/main/README.da.md#strata-som-lokal-worker). Strata kalder den det samme som den almindelige Glimmer, så den står først på listen, når Strata's opsætning peger på dens egen fil. Strata har én model ad gangen: skal workeren bruge den anden, starter orchestratoren Strata igen med den (cirka et minut), men ikke mens Strata svarer en anden worker; skiftet siger, at Strata er i brug med den model.

## 4. Valgfrit ekstra

```powershell
# The shared web page starts by itself when you log in to Windows, and again within a minute if it closes
.\autostart.ps1

# Push notifications
python orchestrator.py notify
```

Se [Websiden](Web-View-da), [Push-beskeder](Push-Notifications-da) og
[Fjernadgang med Tailscale](Remote-Access-with-Tailscale-da).

## Næste

→ [Kom i gang](Getting-Started-da)
