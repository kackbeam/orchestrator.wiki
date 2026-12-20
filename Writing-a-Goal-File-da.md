[English](Writing-a-Goal-File)

# Skriv en målfil

Målfilen er det vigtigste input. Planlæggeren læser den igen før hver milepæl, så alt, der
skal gælde for hele projektet, hører hjemme her. Uklare mål giver uklare milepæle.

## Hvad et godt mål indeholder

| Afsnit | Hvorfor |
|---|---|
| **Mål** | Hvad projektet skal kunne, i få sætninger. Planlæggeren måler hver milepæl op mod det. |
| **Faste rammer** | Sprog, framework, versioner, hvad der ikke må ændres, hvad der kræver dit ja (fx "ændr aldrig det offentlige API uden at spørge"). |
| **Mappestruktur** | Hvor kode, tests og værktøjer ligger. Workere rører kun de filer, deres opgave nævner. |
| **Faser** | Den grove rækkefølge. Planlæggeren laver faserne om til milepæle, én ad gangen. |
| **Testmiljø og grænser** | Hvad der kan testes automatisk, og hvad der ikke kan (hardware, et tv, en telefon). Testene er det, orchestratoren afgør en opgaves færdiggørelse ud fra. |
| **Dine regler** | Fx "commit pr. trin", "dokumentér i analyse.md", "ingen downloads", "spørg før data slettes". |

## Tips

- **Gør "færdig" testbar.** Hver opgave skal have en testkommando, orchestratoren selv kan køre.
  Kan noget kun tjekkes af et menneske, så skriv det – så planlægger planlæggeren et
  tjekscript plus et spørgsmål til dig i stedet.
- **Skriv hvad der ikke skal laves.** Ellers bygger en hjælpsom model det måske.
- **Nævn rækkefølgen efter risiko.** "Bevis først at X overhovedet virker, byg så resten" holder
  de første milepæle små og billige.
- **Hold den opdateret.** Du kan rette målfilen mellem milepælene; planlæggeren læser den igen
  før den næste. `HANDOVER.md` og `analyse.md` fortæller, hvad der faktisk skete.
- **Nævn sandkassen.** dsh-workere kører i en sandkasse: browsere, emulatorer og programmer
  med vinduer kan ikke starte der. Tests, der har brug for dem, går gennem
  [testbroen](Sandbox-Test-Bridge-and-Image-Tool-da).

## Skelet

```markdown
# Goal
A small web app that ... It must run on ... for ...

# Fixed constraints
- Python 3.12, no external packages
- Do not change files under vendor/
- Ask me before changing the database format

# Folder structure
src/  – application code
tests/ – test_*.py, run with python -m pytest
tools/ – helper scripts

# Phases
1. Core data model and file format, with round-trip tests
2. Command line interface
3. Web UI
4. Packaging

# Testing
- Everything in src/ is testable with pytest
- The web UI is checked with a headless browser via the test bridge
- Real-device testing is done by me; plan a checklist for it

# My rules
- One commit per task
- Document each milestone in analyse.md
```

Et rigtigt (dansk) eksempel ligger i [`examples/mål-eksempel.md`](https://github.com/kackbeam/orchestrator/blob/main/examples/m%C3%A5l-eksempel.md).
