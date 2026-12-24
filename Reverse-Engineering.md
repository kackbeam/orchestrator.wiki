[Dansk](Reverse-Engineering-da)

# Reverse Engineering

Pick one or more programs, write what you want to know, and get a project the orchestrator can analyse.
The programs are only read. They are never started, installed or changed.

## From the web view

1. Open the project picker and press **🔬 Reverse engineer et program** (reverse engineer a program), or press **Vælg et program** (choose a program) on the card at the top of the Orchestrator tab.
   The sheet is divided into sections: **📦 Programmet** (the program), **❓ Dit spørgsmål** (your question), **📁 Hvor projektet skal ligge** (where the project goes), **🧠 Modeller og regler** (models and rules) and **🧰 Værktøjer** (tools).
2. Press **📂 Browse** and pick one or more files (up to 20). On the PC itself it opens Windows' own file dialog, where Ctrl+click marks several files; from another device (phone, Tailscale) the button reads **📂 På pc'en** (on the PC) and a file browser opens in the page. It lists folders and program files only (exe, dll, msi, apk, jar, zip, 7z, rar, cab, so, adf …), leaves hidden and system folders out, and has shortcuts to **Skrivebord** (desktop), **Overførsler** (downloads), **Dokumenter** (documents) and the drives. In the page's file browser, Ctrl+click marks several files (on a touch screen, tap the icon), also across folders. You can still type the paths, one per line.
   From another device, the button beside it picks one or more files from the device's own storage: **📱 Vælg fra telefonen** on a phone or **💻 Vælg fra denne computer** on a computer. The files are sent in pieces of 4 MB with a progress bar and **Annuller** (cancel), one after another; a lost piece is sent again, so a short drop or a locked screen doesn't cost the whole file. It is all or nothing: cancelling or a failure also removes the files already sent. They wait in `re-uploads\` in the orchestrator folder and are deleted when the project has its own copy; leftovers more than a day old are cleared the next time you send a file.
3. Write your question. A precise question gives a better and cheaper answer than "how does it work".
4. Under **Arbejdsmappe** (working folder) you choose where the analysis project goes; each analysis gets its own subfolder in it. Leave it empty to put it next to the orchestrator. Type a full path, or press **📂 Browse** to pick a folder: Windows' own dialog on the PC itself, or the page's own file browser from another device, where you go to the folder and press **✔ Vælg denne mappe** (choose this folder). In the page's file browser, **➕ Ny mappe** (new folder) opens a field where you type a name and press **Opret** (create); the folder is created and opened. Folders used before are suggested. A folder that does not exist is created, and the folder must not lie inside a project.
5. Under **Planlægger** (planner) you choose the planner that starts the analysis: DeepSeek, Claude (Opus, Sonnet or Haiku), an NVIDIA model, a Gemini model, an OpenCode Go model or a local model (you can pick which one). Under **Worker** you choose the worker that does the tasks: DeepSeek Flash, Claude (Opus or Haiku), an NVIDIA model, a Gemini model, an OpenCode Go model or a local model. Both can be changed later under ⚙ → Kørsel. With **Brug kun den lokale model** (use the local model only) ticked, both lists show only local models, so nothing may leave the PC, and the cheat guard asks you every time instead of asking Claude. The page remembers your choices. Each entry in the lists shows the model's context window (e.g. 64k, 256k or 1M tokens) and its speed from the latest speed test (⚡), when it has been tested. For the worker, each entry also shows its average worker score
across all projects (⭐ average and number of milestones in parentheses), when it has one. A local planner always gets 64k.
6. Under **Ekstra regler til workeren (valgfrit)** (extra rules for the worker, optional) you can write your own rules for the worker, at most 4000 characters. They are put into every task together with the worker's fixed rules, which are listed below the field. The rules are saved in the new project as `worker_extra_rules`, so you can change them later on the Orchestrator tab; they are kept too when **Brug kun den lokale model** is ticked. The page remembers what you wrote.
7. Press **🔬 Gør klar til analyse** (prepare for analysis). It runs in the background, one job at a time.
8. Press **▶ Start analysen** (start the analysis) and approve the plan as usual.

The answer ends up in `findings\svar.md` in the new project.

## File types and tools

| File | What happens |
|---|---|
| msi, zip, 7z, rar, cab, NSIS installers | Unpacked with 7-Zip, then the main program is picked |
| C# (.NET) and Unity games | Decompiled to source code with ILSpy |
| apk and jar | Decompiled to source code with jadx |
| Other exe, dll, so (machine code) | Analysed with Ghidra |
| Amiga disk (.adf) | Read by `amiga.py`: the programs on the disk are converted to ELF and analysed with Ghidra (the 8 largest; a disk with only data is skipped) |
| Amiga program (hunk file) | Converted to ELF by `amiga.py` and analysed with Ghidra |

Files in one project must be of the same kind: machine code (Ghidra) or files that are
decompiled to source code; a mix is refused. They share the question and become one project.
Machine-code programs get their own facts, and a report claim names its program with
`"program"` (with one program the name may be left out); source code gets a folder per
program under `work\source`. Amiga hardware registers get their usual names, and addresses
the program itself points to become functions in Ghidra.

When Ghidra imports a machine-code program, it also decompiles every function, up to 20
minutes; what is left is decompiled when asked for. Each function's code is saved in
`work\code\<program>\0x<address>.c`, with its callers, calls, imports, strings and constants
at the top, and the lists `_functions.txt` and `_strings.txt` beside it. Looking up a function
then reads this folder, so Ghidra only starts for a function without saved code.

REA adds an extra overview when it is installed. Inno Setup installers cannot be unpacked: pick the
program file itself. In an msi, files over 20 MB without code (sound, graphics) are left out.

## Missing tools

A missing tool has a **⬇ Hent** (fetch) button. Tools only come from a fixed list:

| Tool | Source |
|---|---|
| ILSpy, jadx, Ghidra | The project's releases on GitHub, checked against the published SHA-256 |
| 7-Zip, Java 21 | winget |
| REA | npm (needs Node.js) |

The worker cannot install anything itself.

## Craft Anything for the worker

When [Craft Anything](https://github.com/storytold/craft-anything) is installed and
`ORCH_CRAFT_ANYTHING=1`, the worker also gets 13 of its reading tools for finished programs
(exe, dll, apk, archives). `craft_proxy.py` passes only those tools through, and only for
files inside the project folder; an MCP server runs outside the worker's sandbox, so the
filter is what keeps it to reading. The tools work with dsh and Claude, not Hermes, and add
about 4,300 tokens to every model call. Off by default; on in new reverse engineering
projects, but not for Amiga programs, since it cannot read 68000 code (`craft_anything` in
the settings). Switch it under **Craft Anything til workeren** on the Orchestrator tab.

## Command line

```powershell
python reverse.py tools
python reverse.py install jadx
python reverse.py create "C:\path\to\program.exe" "How is the checksum calculated?" --name my-analysis
python reverse.py create "C:\path\to\a.exe" "C:\path\to\b.dll" "What do they do?" --name my-analysis
```

`create` takes one or more files (up to 20); they become one project with one question and must be of the same kind. Amiga disks (.adf) and Amiga programs work too. `--planner` picks the planner that starts the analysis: `deepseek`, `claude` (with `:opus`, `:sonnet` or `:haiku`), `nvidia` (with `:model`), `gemini` (with `:model`), `opencode` (with `:model`) or `local` (with an optional `:model`). `--worker` picks the worker that does the tasks: `deepseek`, `claude` (with `:opus` or `:haiku`; default `opus`), `nvidia:model`, `gemini:model`, `opencode:model` or `local` (with an optional `:model`). `--rules` gives your own rules for the worker (at most 4000 characters), saved as `worker_extra_rules` in the new project. `--local` uses the local model only and wins over `--planner` and `--worker` (a local model chosen with `--planner local:model` or `--worker local:model` is kept).

## How the answers are checked

Every claim in a report must point to evidence, and `tests\check_report.py` checks that the
evidence exists in the program: a line of the decompiled source, or a constant, text,
import or call that Ghidra found in the function. In a project with several machine-code
programs, the claim names its program with `"program"` and the evidence is checked in that
program's facts. With several source programs, the file path in the claim includes the
program's folder in `work\source`. In C# and Java the quoted code must come from the method
the claim names; field lines and class lines may be cited freely. It cannot tell whether the
explanation itself is right.

In a new project the report review is also on: when the test passes, the report and the
methods it names are compared with the code by the reviewer, and findings that contradict the
code go to the worker once. It only works when the program has source code (e.g. C# and
Java); for machine code there is no source code to compare with, so it is skipped, and the
run says so at start. Turn it off under ⚙ → Kontrol → **Review af rapporter**
(`ORCH_REVIEW_REPORTS=0`); it is off too when **Brug kun den lokale model** is ticked. See
[Report review](Cloud-Worker-and-Reviews#report-review).

## Good to know

- **Test review:** a new reverse engineering project starts with test and report review on (the report review not with **Brug kun den lokale model**); see [Test review](Cloud-Worker-and-Reviews#test-review) and [Report review](Cloud-Worker-and-Reviews#report-review).
- **The worker gets the rules:** in a new reverse engineering project, the project's rules and report format are given to the worker in full as a section of their own, so they are not cut off by the start of the goal.
- **Several machine-code programs:** `tools\ghidra.py` takes `--program NAME` (default: the first program).
- **In Log, Live and the status card:** Ghidra calls show as 🐉 ghidra with the command's arguments (e.g. decompile 0x401a20), and reading REA's overview as 🧬 rea. When there is no tool call to show, the status card says *Slår op i Ghidra* (looking something up in Ghidra) or *Læser REA's overblik* (reading REA's overview).
- **Cloud:** parts of the decompiled code are sent to the chosen planner in the cloud (DeepSeek, Claude, NVIDIA, Gemini or OpenCode Go) unless you tick **Brug kun den lokale model** (use the local model only).
- **Licence:** check that you may analyse the program, and do not share decompiled code you have no right to share.
- **Limits:** packed, protected or very large programs take longer and give less certain answers.
