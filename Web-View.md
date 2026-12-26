[Dansk](Web-View-da)

# Web View

`run` starts a small web server (port 8765) so you can follow and steer the orchestrator from
your phone. There is also a shared page that runs all the time and shows every project.
The interface is in Danish; this page explains it in English. It's built phone-first but
works on a big screen too.

| Home (Hjem) | Plan | Live | Settings |
|---|---|---|---|
| ![Home](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-home.png) | ![Plan](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-plan.png) | ![Live](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-live.png) | ![Settings](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/phone-settings.png) |

## First visit and access

- At start, `run` prints links with a secret key (`?k=…`). Open one **once** on the phone;
  the browser then remembers the key in a cookie, and the address without the key works.
- Choose "Add to Home screen" in the browser menu to get an app icon. In the installed app the page fits the screen Android shows, so the buttons in the bottom bar stay visible.
- The key lives in `web-token.txt` in the orchestrator folder. Delete the file to make a new
  one (the phone then needs the new link).
- Without the key you only get "Ingen adgang" (no access). Changes (answers, pause, settings)
  also need the cookie and a special request header.
- Away from home: use [Tailscale](Remote-Access-with-Tailscale). Never open the port in your router.

## The top card: model status

At the top on the computer, and in **Hjem** on the phone:

- **🧠 PLANLÆGGER** – while the planner works, a big button sits at the top of every tab with what it is doing and how long, e.g. **PLANLÆGGER · Planlægning af næste milepæl · ⏱ 1:05**; tap it to open the Plan tab, where its output is shown live. Reviews have their own reviewers and do not show the button.
- **The phase** – reading the prompt, thinking, writing, calling a tool or running a tool –
  with the model-call number, the number of tool calls and a ticking clock. While a subagent
  works, the phase names the character that plays it, as the log does.
- **What it is doing** – the worker's latest tool call with the same chip and colours as the
  rows in Live: the file and how many lines were added or removed, or the command. A wait on `wait_agent` shows as ⏳ venter (waiting) and reads *Holder pause og venter* (taking a pause and waiting), since the worker also uses it as a plain pause. A long
  command is cut off with "…" instead of running out of the card. It shows
  across phases while there is a tool call in the current turn. When the worker's newest step
  is a wait (`wait_agent`, `job_output` or a pause), the card says what it waits for instead:
  *Venter på sin subagent* (waiting for its subagent) or *Venter på et baggrundsjob* (waiting
  on a background job); a wait that is over is not shown while the model thinks. While the worker waits for a test it ordered through the [test bridge](Sandbox-Test-Bridge-and-Image-Tool), the card says that too: it waits for the test result, or for the review of the test. Otherwise it says in plain
  words what the worker is doing, e.g. *Læser projektinformation* (reading project
  info), *Retter kode* (fixing code), *Dokumenterer fund* (documenting findings), *Beder om en
  testkørsel* (asking for a test run), *Bygger firmware med ESPHome*, *Kører en kommando*
  (running a command), *Venter på et baggrundsjob* (waiting on a background job). A lookup in
  Ghidra shows as *Slår op i Ghidra* (looking something up in Ghidra), and reading REA's
  overview as *Læser REA's overblik* (reading REA's overview). Hover it to see the task and the
  raw tool call.
- **🟠 Claude arbejder** (Claude is working) – when Claude Code is the worker (chosen for every
  task or on escalation), it doesn't run through the live proxy. The status card then reads
  the newest step from the log and shows what Claude is doing and how long since, e.g.
  *Retter kode · 2 min. siden sidste skridt* (fixing code · 2 min. since the last step).
- **A playful word** next to it, in the spirit of "noodling…": *drejer på potentiometeret*,
  *finder gaffatapen frem*, *spoler kassettebåndet tilbage* … It changes every few seconds.
- **A wait bar** when the worker waits on a tool with a time limit (`job_output` with a
  timeout, `Start-Sleep`, …): a bar fills up next to a clock, e.g. **⏳ 3:12 / 10:00 · venter
  højst 10 min** (waits at most 10 min). It turns orange if the time runs out. If the job
  finishes early, the worker moves on and the bar disappears. It is computed from the model
  call's own times, so it's right even if you open the page in the middle of the wait.
- **Five rings** on the right of the card: the worker's context, the graphics card's load,
  its memory, **VRAM**, system **RAM** and the graphics card's **TEMP**. Each ring fills like
  a gauge: the filled part runs green → yellow → red along the ring; the TEMP ring is full
  at 100 °C. On the phone three rings are shown: the worker's context (**WORKER**), the
  planner's context in its latest call (**PLANNER**) and **VRAM**; RAM, load and temperature
  are hidden. The planner's figure is how much of its
  context the planner used in the newest call (each call starts empty); it is saved in
  `.orch/logs/planner-context.json` for all four planners, and reviews do not count. Each ring shows the
  figure in the middle (percent, or °C for TEMP) and fades out while there are no figures
  (the context ring when no model is running). Hover a ring for the context's tokens used of
  total and tokens/s, the card's name, VRAM used of total, temperature and watts, or RAM used
  of total – including how much of the loaded model did not fit in VRAM.
- **A slim segmented progress bar** for the milestone. While a test runs
  outside the sandbox – the worker asking via the
  [test bridge](Sandbox-Test-Bridge-and-Image-Tool), or the orchestrator's own test after the
  worker is done – the top of the status card shows **🧪 Tester** (testing) with a clock
  counting from the request (e.g. **🧪 Tester · ⏱ 2:05**); the test's name is on hover. The
  activity line says **Kører opgavens test** (running the task's test), or **Workeren venter
  på testen** (the worker waits for the test) when the worker ordered the test and still
  waits for it – also while it calls `job_output` or `wait_agent` meanwhile. The active
  segment of the progress bar turns amber-striped. After the documentation, while the
  milestone's tests run again, the card shows **🧪 tester milepælen · ⏱ m:ss** (testing the
  milestone) with the clock and the newest gate result, e.g. *Senest: M15.T3 bestået* (latest:
  M15.T3 passed); when the gate is green, **⭐ bedømmer workeren** (grading the worker) is shown
  while the worker score is written. The status card is shared by all tabs.
- **When it has stopped**, the card says why and when, e.g. *kl. 22:14 · Du satte pause efter
  opgaven* (you paused after the task). The reason is what actually stopped the run: you
  (pause, Ctrl+C, stopping at a question), the planner finding the goal reached, the daily
  budget running out, or an error. Errors are shown in red. The reason is read from
  `.orch/STOPPED.json`, or found in the log when the run was paused; if none is known, it
  says *ingen årsag registreret* (no reason registered).

On the computer the footer first shows the milestone's passed tasks and estimated time left, e.g. **✅ 2/5 · ⏳ ≈ 12 min**, then the time on the task and the attempt, plus **📝 Tip** and **⏸ Pause**. On the phone the footer is hidden, and these parts sit in **Hjem**.

- **The crew** – while subagents work, up to three characters stand in the footer on the computer and in **Hjem** on the phone:
  **BitCruncher** (an 8-bit figure), **J-Rod** (an alien with a tinfoil hat that grows with his
  level) and **Boo** (a ghost). Each stands for one
  subagent and says in a few playful Danish words what it is doing (reading a file,
  searching …). When it finishes it says so for a moment, and its
  place can go to a new subagent. A tap opens its profile on the **👾 Crew** tab (also from its
  character in the log). Each keeps its character while it works, and they disappear when the
  attempt ends. A scout the orchestrator sends out before a big task also disappears when its
  overview goes into the worker's prompt, or when it fails or gives no overview. On the phone
  they get a line of their own above the buttons. In the log, every
  row of a subagent shows the same character's name, and the first and last also say
  `agent · <name>`.

- **Important messages** – errors, the daily budget being used up, the model going in circles and a task running too long are shown large in the footer on the computer and in **Hjem** on the phone for 12 hours, newest first, whether or not push is set up. The message shows the time and how many more there are; tap it to hide it and older messages.

- **🧠 Planner → 🛠 Worker** next to the project name: while the run is going, two small pills
  show the planner and the worker on the current task, e.g. **🧠 Planner DeepSeek → 🛠 Worker
  Qwen4 35B · 64k**. The worker comes from the task's start line in the log (icon and model),
  with the run's worker as fallback. On the phone the pills sit under **Mere** (under
  Modeller), and the words Planner and Worker are left out; they disappear when it has
  stopped. The worker pill also shows the worker's speed
  on its last model call, e.g. **⚡ 42 tok/s**. A new attempt with the same model keeps the last
  measurement. If you choose another worker or model while the run is going, a yellow badge
  with ⏳ and the chosen model's short name appears below the worker pill until the run uses
  it from the next task; then it disappears. On the phone the badge gets a row of its own
  below the pills. If there is no measurement (a fast model with short answers rarely writes for
  3 seconds), the model's newest speed test is shown with **≈** instead, and hover says it
  comes from the speed test. If the live proxy's summary only gives the call as
  whole minutes (an older proxy), the speed is estimated from that and shown with **≈** in
  front. Tap a pill to switch: a list opens with the
  choices grouped by Claude Code, local and cloud, with a heading per provider under cloud (DeepSeek, OpenCode Go, NVIDIA and Google Gemini) (for the worker: Claude Opus or
  Haiku for every task, all tasks in the cloud, a local model, or a local model with the
  cloud as fallback). The choice is saved at once and used
  from the next task; the task that is running is finished first. Each model in the list shows
  its speed from the latest speed test, e.g. **⚡ 42 tok/s** (amber when under 15 tok/s, and
  "svarede ikke", "nede" or "fejlede" in red when the test failed), with the date added when
  it was not measured today. The header notes that ⚡ is the speed from the latest speed test.
  Each model also shows a context number, e.g. **256k** or **1M**: how many tokens the model
  can hold. For a local planner it is always 64k, which is what it runs with; a cloud worker
  uses at most 256k of the model's context. Local models' numbers come from the dsh profile;
  Strata's comes from its own model. For each model a **💭** badge shows the thinking levels it
  can be set to, e.g. **💭 lav · høj · maks**; hover it to see the model's own default.
  In the cloud model lists the two OpenCode Go models that use least of the subscription per
  call are marked **billigst** (cheapest) and the two that use most **dyrest** (most
  expensive), ranked by how many calls the 5-hour limit lasts for; DeepSeek's own models are
  marked **koster kredit** (costs credit). Hover a mark to see the price per million tokens in
  and out and how many calls on 5 hours it lasts for.
  A worker with a worker score also shows its average across all projects, e.g. **⭐ 7,5 (4)**:
  the average and the number of milestones in parentheses. Only the best kind of score a
  model has counts: from a judge with a review, from a judge without one, or calculated.
- **☁ Kun sky** (cloud only) – a switch next to the planner and worker pills, shown unless
  Claude is the worker (also while the project is stopped). On sends every task to the cloud;
  off runs on the local model only. The choice is saved at once and used from the next task.
- **☀️ Skærm** (screen) next to the project name keeps the phone's screen on while the page is
  open. It needs https (the Tailscale address) and remembers your choice. On the phone it is
  the **Hold skærmen tændt** switch under Mere.
- **📝 Tip** sends a message to the worker. Your message outranks the task and its "done
  when"; it is added to the worker's next model call while it works (via the live proxy) and
  to every later attempt at the task. A message written before the task starts is repeated in
  every model call too, like those written while it works. The order's rules are sent in full
  in the first 3 model calls of an attempt; after that only the message itself, with a note to
  follow it without mentioning it again and to move on with the task once it has done what
  the message asks. A new message is sent in full, and each attempt starts over. It
  carries a code that only the orchestrator knows, so
  text in a file cannot pass for one. If the worker says it cannot follow it, you get a push
  and the message shows **✋ workeren følger den ikke** (the worker does not follow it) under
  **Sendte beskeder**. A tip from the planner does not outrank the task and is given once.
  The same sheet can ask the planner (the one chosen in the header) for one concrete tip about the
  project, with an optional question. The answer shows a short explanation and the message to the worker. A tip asked for here is sent to the worker as soon as it is ready (also when the sheet is closed), and the sheet shows **✓ Givet til workeren:** once the worker has seen it; until then it reads **⏳ Lagt i kø til workeren (se Sendte beskeder nedenfor):** (queued for the worker – see Sent messages below). Under **Sendte beskeder** a tip that never reached the worker because the task finished shows **⚠ <task> er færdig: aldrig givet til workeren** (the task is done: never given to the worker), and it can be removed with **Fjern** (remove). You can take it back until the worker has seen it; then, as when the tip is not about the coding or the worker started another task meanwhile, the sheet offers **📨 Send planlæggerens tip til workeren** (send the planner's tip to the worker) and **✏️ Rediger først** (edit first), which puts the text into the message field, where you can change it before sending.
  While a task runs, the button becomes **💡 Bed planlæggeren tjekke workeren** (ask the planner to check the worker): the planner sees what the worker is doing right now, the changes and the test output, and judges whether the worker is on track, going round in circles or off course. The answer shows the verdict (✅ På rette kurs, 🔁 Kører i ring or ↪ På vildspor). A worker on track gets no tip; otherwise the tip is sent to the worker at once.
  The planner runs in the background, and the answer is kept in `.orch/PLANNER_TIP.json`, which is not committed.
  Asking for a new tip hides the previous one at once, so its send button cannot send the old tip.
  While the planner works, the sheet shows how long the tip has waited (from 5 seconds). After 20 seconds it explains that a local model answers one thing at a time and may be in the queue behind the worker, the planner or another program on the PC; a cloud planner says after 90 seconds that it takes longer than usual. **⏹ Stop tippet** (stop the tip) stops the process, so the call also leaves the queue at Ollama; an answer to a stopped tip is thrown away. If no answer has come after 15 minutes, it is shown as failed.
- **💡 Ønske** (wish) asks for a new feature for the planner, which takes it into the next
  milestone with code, test and documentation. The sheet shows your wishes with status: waiting
  for the next planning, planned in M*n*, done, or deferred with the planner's reason. A wish
  there was no room for in the milestone stays waiting and comes along with the next milestone
  by itself (at most three times in a row), shown as *⏳ venter, ikke plads i M*n*: …* (waiting,
  no room in M*n*); one that cannot be done is put off with a push, so you can choose. Editing
  or retrying a wish starts the count over. Waiting and deferred wishes can be edited, retried
  or deleted; done ones can be removed. A badge shows how many are waiting. A planned wish is
  written into the project's goal.
  **✨ Gør ønsket mere præcist** asks the planner (the one chosen in the header) to turn the wish into
  a precise order first. The proposal also lists what the planner chose itself and what you should
  decide. **Brug forslaget** puts it in the text field, where you can change it before you send it;
  **Kassér** drops it. The proposal is kept in `.orch/WISHES_DRAFT.json`, which is not committed.
- **⏸** stops *after this task*, *after this milestone* or *at a set time* (no new task starts
  after it). The button shows what's set. On the phone the button is called **⏹ Stop**; it
  opens the same menu.
- **⛔ Nødstop** (emergency stop) appears while the orchestrator runs. Tap it twice: the run
  is killed at once, and the current task is not finished (its changes stay uncommitted).
  After the first tap the button turns red and says *⚠ Tryk igen for at stoppe* (tap again to
  stop); the second tap must come 1–5 seconds later – a quick double tap doesn't count.
  **⏸ Pause** (on the phone **⏹ Stop**) finishes the task first.
- When the project shown is stopped, the same button turns green and becomes **▶ Start**. It
  starts the project. If another project is running, the sheet offers only to pause the other
  first; only one project runs at a time, so the new one then starts when the running task is
  committed. A project can also be put in the queue.
- **🌅 Morning card** – after a night's run, a card at the top sums up what happened per project
  (passed, failed, milestones, cost, crashes). The details start folded; the ▾ button opens
  them. See [Push Notifications](Push-Notifications#morning-report).

## On the phone

On a phone the page has a dashboard of its own. The tabs sit at the bottom: **Hjem** (home),
**Plan**, **Arbejde** (work), **Crew** and **Mere** (more).

- **Hjem** gathers the status card with three gauges (the worker's context, the planner's
  context and VRAM), the milestone with the current or next task, the one after and the time,
  the crew, the buttons, and **Seneste nyt** (latest news): the newest five log lines worth
  knowing, newest first, with errors and passes marked. The worker's own small tool failures
  are left out there. **Hele loggen ›** opens the log.
- **Arbejde** holds **Log**, **Live** and **To-do**, chosen in a bar at the top of the tab.
- **Mere** holds **Reviews**, **Orchestrator**, **System og forbrug** (system and usage),
  **Indstillinger** (settings) and **Modeller og test** (models and test), the planner and
  worker pills and the **Hold skærmen tændt** (keep the screen on) switch.
- A subpage has a bar with **‹ Mere** and the page's title. The phone's back button goes back
  within the tab first.
- Swipe sideways to switch tab: Hjem, Plan, Arbejde (its views), Crew and Mere; the ends stop.

## On every screen except a phone

Every screen except a phone gets the computer's dashboard. The tabs are a menu on the left:
**Hjem**, **Log**, **Live**, **Plan**, **Crew** and **Mere**; in a narrow window the menu
becomes a strip of icons, and **To-do** appears there too. **Mere** gathers **Reviews**,
**Orchestrator**, **Dokumentation**, **System og forbrug**, **Indstillinger**,
**Modeller og test** and **Hold skærmen tændt**, and **Nulstil vinduernes størrelse**.

**Hjem** shows the status and gauges, the milestone, the latest news, **📍 Lige nu**,
**🗺️ Det store billede**, and who reviews the work, all on one screen. Drag the small bars
between the windows on Hjem, Live and Log to change their width, and the bars under the
windows on Hjem to change their height. A double click gives one window the standard size
again, and **Mere → Nulstil vinduernes størrelse** resets them all. Each browser remembers its
own sizes.

The **Hvem gennemgår arbejdet** card on Hjem lists who reviews what – Test reviewer, Milepæl
reviewer, Fejl reviewer, Worker reviewer and Snydvagt – with who does it: a model, or **fra**
(off), **beregnet** (calculated) or **dig** (you). Click a line to choose its model in the
same picker as the planner and worker; the choice is saved at once and used from the next
task. A choice the run has not taken yet is amber with →. The line for the review running
right now is blue, and while a run is going it shows what the run uses.

The cards **📍 Lige nu** (right now) and **🗺️ Det store billede** (the big picture) read the
project's files and the log directly, and the chosen planner writes the explanation in plain
Danish:

- **📍 Lige nu** (right now): a status (**Kører**, **Prøver igen**, **Venter på dig** or
  **Stoppet**), the attempt and how long the task has run, what the task is about, what is
  done and what is missing, and what the worker is struggling with. Done points come only from
  what a test run, a review or a tool answer in the log has shown. The planner also gets the
  latest test run's output, so it can say why a test failed.
- **🗺️ Det store billede** (the big picture): what you can do when the milestone is done, the
  latest events, and the next tasks.
- **👤 Skal du gøre noget?** (do you need to do anything?): yes if a question waits for you,
  otherwise no – or that the project is stopped.
- **🧠 Planner and 🛠 Worker**: a brain and a gear light up
  while the planner and the worker work – the brain pulses, the gear turns – with a name and
  what they are doing and for how long (e.g. **PLANLÆGGER** (planner), **REVIEWER** or
  **TÆNKER** (thinking) with the planner's text, and **WORKER · arbejder på M1.T2** (working
  on M1.T2)). While they rest, the cards are dimmed and say *holder fri* (resting).

The planner is asked again when something has happened: a new task, attempt or question, or a
new event in the log. It is asked at most once a minute, 5 minutes after an event in the log
and 15 minutes while the worker just works on; after a failure it waits 10 minutes before
trying again. With a local planner the cards wait while the project runs, so the planner does
not take the graphics card from the worker. The answer is kept in `.orch/INFO.json` (not in
git) and shown only while it is about the current task; the page asks every 5 seconds.

## Tabs

### Log
Everything the console prints, as readable rows: time, an icon per kind of line, text. Each
task is a foldable card with its status colour and chips (running / passed / failed / sent back / stopped,
attempt, tool calls, duration, model). Finished cards fold themselves. The time is shown once a
minute; hover over a row to see its own. Tool calls get a
coloured chip by kind – read, edit or run; Ghidra and REA have their own (🐉 ghidra and 🧬 rea)
– and rows highlight on hover. The context share is
only shown when it moves (at least 3 points, or at or above 70 %), so a run of identical
percentages doesn't clutter the log. The worker's result (» RESULTAT) is shown as its summary
text rather than raw JSON. Lines from a subagent carry 🧩 and its character's name on every row; the first and last row also show the subagent's name, e.g. `agent · spejder` (agent · scout). The same
tool call or remark the worker repeats is collected into one row with a counter, e.g. ×3; a
repeated wait on a background job (`job_output`, `wait_agent`) is collected too, even when
one other line stands between.

A wait the worker takes with `wait_agent` shows what it is waiting for and how long, e.g.
**⏳ venter på testresultat op til 5 min** (waiting for the test result, up to 5 min), *på en
subagent* (for a subagent) or *på et baggrundsjob* (for a background job), from what it last
started; under a minute the time is shown in seconds, and with no time given, 30 s.

- Filters **Alle / Vigtige / Fejl** (all / important / errors); **Fejl** shows the number of warnings
  (yellow) and errors (red) in the shown log.
- **⇕** folds all tasks, or unfolds them when all are folded.
- 🔍 search hides non-matching rows.
- Paths are shown relative to the project, file names in bold; long tool lines fill the row
  and end in "…"; click the row to see the whole command.
- A 👁 line from the image tool can be clicked (or opened with Enter): a sheet shows the picture or the video's frames that the vision model saw, with the question and the answer. It comes from a copy kept in `.orch/logs/vision` (the newest 200 per project). An older line shows the project's file as it is now.
- **🧾 Task details**: the commit diff, the last test output, the review, the guard's decisions
  and the worker's reply. **🛡 Vagten** lists each flagged change: what the guard reacted to,
  whether the guard or you decided, the judge and its confidence, summary, reasons and any
  message to the worker. On a computer they open in a column to the right of the log; the
  column is as tall as the visible log and scrolls on its own.
- On the phone the open task's header is one low line with id, title and 🧾, and stays just
  below the bar while the log scrolls – also when the phone's font is set larger. Folded
  tasks still show status and model.

![Log on a computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-log.png)

### Live
The model while it works, split in three:

- **💭 Overvejelser** (thoughts) – the model's thinking, grouped per model call. Each round
  is a soft card with one continuous side line; code in thinking is shown as code blocks,
  and inline `code` and numbered points are highlighted. When a round is folded, its header
  shows a short preview of the first thought.
- **🛠 Handlinger** (actions) – each model call is a card with its tool calls: files read,
  edits shown as a small diff, files written, commands run (with the description and the full
  command when opened). Tool calls have coloured chips by kind (read, edit, run); a Ghidra
  call shows as 🐉 ghidra with the command's arguments (e.g. decompile 0x401a20), and reading
  REA's overview as 🧬 rea. A `wait_agent` pause shows
  what it waits for and how long, as in the Log. A model
  answer in JSON (e.g. a review or a plan) is shown as quiet code with the field names
  highlighted, one finding per line. A subagent's model calls are cards of their own, marked 🧩 with the subagent's name and task; its own to-do list is not shown as the worker's. The card's header stays at the top while you scroll and
  shows the newest tool call with the same chip, so it is seen without scrolling; a long
  folder is cut to its last part.
- **📋 To-do** (right side) – the worker's own to-do list if it made one, otherwise the plan
  and steps extracted from its thinking. The current item comes first, then the pending ones,
  then the done ones; a plain numbered plan keeps its order. The step log stands above the
  plan from the thinking, with the newest step at the top.

On the phone, Live shows 🛠 Handlinger only and 📋 To-do is chosen in the bar under Arbejde;
in a narrow window To-do is in the left menu; 💭 Overvejelser is not shown. On a wide screen the
three panes stand side by side as equal, fixed columns, and there are no extra tabs. "↓ nyeste"
(newest) resumes following.

![Live view on a computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-live.png)

### Plan
- **The tree on the left:** every milestone with the newest first, its status and how many tasks
  are done. The chosen milestone is unfolded to its tasks (**✓** passed, **✕** failed, **↷**
  skipped, **↳** split into smaller tasks, **▶** in progress). Click it again to fold it. With
  more than five milestones there is a field that finds a milestone or task.
- **The info window on the right** explains what you choose. Until you choose something else it
  follows the current milestone. On a phone you see the tree first; tap a milestone to read it
  and **‹ Milepæle** to go back.
- **While the planner works**, its output is shown live at the top of the info window: the
  heading says whether it is reading the task, thinking or writing, and when the answer is
  done, along with the model and how long since the last output; a local model may take a
  few minutes to load before the first word. It is the same live file the Live tab reads, and
  it disappears when the tasks take over.
- **Before the first milestone exists**, the Plan tab says whether the planner is already at
  work on it, or that **▶ Start** makes the first.
- **A milestone:** a short text about how it is going or how it went, with key figures for tasks,
  working time, estimated time left, attempts and what the cloud cost. Below that:
  - **🧪 Milepælens test** (the milestone's test, on a milestone with a passed test): runs the milestone's last passed test (usually the combined gate) or all its passed tests again, outside the sandbox and on the project as it is now. It shows each test's result and output and the files the test changed without committing, and can be stopped. A run started meanwhile waits for the test.
  - **💡 Hvorfor denne milepæl?** (why this milestone): the planner's reason.
  - **📋 Opgaver** (tasks): what each task gave, or its goal if it is not done. The current task
    has a live line. Click a task to read more.
  - **🙋 Dine ønsker** (your wishes): those that are part of the milestone (✅), those there was no room for in this milestone (⏳) and those put off (⏭).
  - **⭐ Workerens karakter** (the worker's score): after the milestone, each model that worked in it gets a 1–10 score with a few sentences on how it went and what cost extra tries, plus up to three plus and minus points. A line below sums up the counted facts: tasks, attempts, failed tests, repeated tool calls and tool errors. A small label says who judged it (*bedømt af Claude* or *bedømt af DeepSeek*) or that it was calculated from the numbers (*regnet ud fra tallene*); when nobody reviewed the milestone's work it adds *· ingen review af arbejdet* (no review of the work). Off with `ORCH_WORKER_SCORE=0`.
  - **🧐 Gennemgang af milepælen** (review): the reviewer's summary and findings. A finding shows when it happens (`Sker når: …`).
  - **🕒 Tidslinje** (timeline): every attempt on a time axis, coloured local / cloud / Claude / failed.
- **A task:** its status in one sentence, its goal, what came out of it and the review findings.
  **🛠 Tekniske detaljer** (technical details) holds the changes, the test output, the test
  command, the files and the message the worker got. **🛡 Vagten** shows the guard's decisions.
- **🗺️ Overblik over projektet** (project overview): the project's goal, totals, and **📈
  Milepælene side om side**: one bar per milestone, as long as the worker's time, coloured by
  attempts per task (amber from 1.5, red from 2.5). Click a bar to open the milestone.
- **🎯 Projektets mål** (the project's goal) has a **✏️ Ret eller tilføj** (edit or add) button
  that opens the whole goal in a text field, so you can change it or write new points at the
  end. It can only be saved while the project is stopped. The change applies from the next
  milestone that is planned; milestones already in the plan are not changed. If the goal was
  changed elsewhere meanwhile, it is not overwritten, and you can copy your text. An unsaved
  change is remembered if the sheet is closed.
- **🔧 Nyt eller reparation?** (new work or repairs): a bar showing how much of the time went
  to new work and how much to repairing earlier work (tests, documentation and review
  findings), with a warning after two repair milestones in a row. The planner marks each task
  as `product` or `repair`; for older milestones the title decides. A milestone that is mostly
  repairs is marked **🔧 reparation** in the tree, and when two in a row were, the approval
  question warns if the next one is too.
- **↺ Start forfra** (start over) on the current milestone resets it: the milestone's tasks
are the same, and the plan stays. On an older milestone, **⏪ Rul tilbage hertil** (roll back
to here) takes the project back to before it; the milestones after it leave the plan, because
they were built on it. The old work stays in git, and a copy of the plan is saved in
`.orch/logs/`. The sheet offers these choices:
  - **⏪ Rul filerne tilbage** (roll the files back), and run the milestone again: the project's
    files return to how they were before the milestone. It is done with a new git commit, so
    history is not rewritten; uncommitted changes are saved with `git stash`. The sheet shows
    how many files, and warns if commits the orchestrator did not make are removed too (they
    are listed). It cannot be used when the milestone's start point is not in git.
  - **🧠 Rul tilbage, og planlæg på ny** (roll back and plan again): the planner proposes a new
    milestone, which you approve. On the current milestone it leaves the plan too.
  - **📁 Behold filerne** (keep the files): the tasks run again on top of what is already made.
    Only on the current milestone.
  When milestones leave the plan, their wishes go back to waiting for the planner, and lines in
  the goal marked with them are taken out; with **planlæg på ny** the chosen milestone's wishes
  go back too, and when it runs again its done wishes are planned again. A running run is
  stopped at once and started again; if another project is running, the milestone is reset and
  you press ▶ Start when that one finishes. A task that was split runs again as its parent, and
  a task escalated to the cloud starts on the local worker again. Review, worker score, doc
  gate and finish time are cleared. A restart needs a second tap. The button is not shown
  before the milestone is approved.
- **🗑 Slet opgave** (delete task) removes a task that has not begun from the current
  milestone. While the project runs, the task is removed before the worker starts the next
  task, and the task is marked **🗑 slettes** (will be deleted). The milestone's only task
  cannot be deleted; use **⏪** to have the milestone planned again. It needs a second tap.

### Orchestrator
Shows how the worker is instructed. On a wide screen the cards stand side by side – two columns from 900 px and three from 1600 px – and each setting has its name and help text on the left and the field on the right:

- **🔬 Reverse engineering** – a card at the top with a **Vælg et program** (choose a program) button that opens the same sheet as in the project picker; see [Reverse Engineering](Reverse-Engineering).
- **Ekstra regler til workeren** (extra rules for the worker) – your own rules, saved with the settings (`worker_extra_rules`, up to 4000 characters) and added at the end of the prompt to every worker attempt from the next attempt. An attempt already running uses the old rules.
- **👁 Billeder og video** (images and video) – the model that describes images and video for the worker. Choose **Qwen4 35B** (the default: more thorough, but 37 GB, so a lookup can take minutes and Strata pauses meanwhile) or **Qwen 2.5 VL 7B** (small and fast; sits beside the worker's model – on the graphics card when it is free, otherwise on the CPU). The choice applies to all projects from the next lookup, and a model Ollama hasn't pulled can't be picked.
- **🎓 Lærte regler** (learned rules) – rules the worker model has "learned" from its own weaknesses. When the test review, or the report review in reverse engineering projects, keeps sending the model's tasks back for the same kind of fault (at least three tasks from two milestones), a judge suggests a short rule against the most common kind; it may sharpen one of the worker's fixed rules (shown with **Skærper en fast regel**), and a rule that names a file, an identifier, a milestone or a project's own term, or uses an example from a project, is refused. A rule can be limited to reverse engineering or firmware tasks with **Kun reverse eng.** (only reverse engineering) and switched back with **Til alle opgaver** (to all tasks). Otherwise, when the same weakness shows up in at least two milestones' score reviews, a judge suggests a short rule against it. A suggestion waits until you approve it with **✔ Brug**, edit it with **✎ Ret** or reject it with **✕ Afvis**. A rejected rule is not suggested again and can still be used with **↩ Brug alligevel**; an approved rule can be removed with **✕ Fjern**. The rules belong to the model, not the project, and are used from the next attempt in every project, regardless of context size or where it runs (the context size in a local model's name does not matter; the same model shares rules in Ollama, Strata and the cloud); a rule from the test reviews shows how many tasks were sent back before and after it was approved, and the other kind shows the model's average score before and after. A task also counts as sent back when the worker got the findings while still on the task and fixed them. A badge on the tab shows how many suggestions wait. At most 8 approved rules per model. Off under ⚙ → Kontrol.
- **Kørsel og budget** (run and budget; in the groups **Grænser**, **Sky** and **Review** – limits, cloud, review) – **Worker-timeout (minutter)**: how long a worker may run on one attempt before it is stopped (5–600; default 150 min for dsh and 90 min for Hermes). **Dagsbudget for DeepSeek ($)**: daily DeepSeek budget (0–1000; empty = no limit); when it is spent, the rest of the day runs locally, and it counts all projects. **Review af milepæl** (milestone review), **Review af tests** (test review) and **Review af rapporter** (report review of the analysis reports in reverse engineering projects): Til or Fra (on or off; default Standard = on; report review is off by default, but on in new reverse engineering projects that may use the cloud, and important findings go to the worker once; it only works when the program has source code, not for machine code). **Karakter til workeren** (worker score): Claude, DeepSeek or Fra (off; default Claude); after each milestone the worker model gets a short review and a 1–10 score, and if the judge can't answer it is calculated from the numbers. **Lærte regler** (learned rules): Til or Fra (on or off; default Til); suggests a rule when the test review keeps sending the model's tasks back for the same kind of fault, or the same weakness recurs in the worker model's reviews, and uses the approved rules in this project. Requires the test review or the worker score. Fra: no suggestions, and the rules are not used here. **Højst ☁-opgaver pr. milepæl** (max ☁ tasks per milestone): 0–50; default 4. **Cloud-worker**: Til, Fra or Kun sky (on, off, cloud only); Til sends the hard tasks and the task after 2 failures to the cloud and costs API credit. **Worker-tænkning** (worker thinking): Fra, Lav, Mellem, Høj or Maks (off, low, medium, high, max; default the model's own). Works with local models (Ollama, Strata, Hermes), Claude Code and the cloud models; a model without the level uses its nearest one, and if the server refuses it, the worker asks again without it. A lower level does not apply to hard tasks handed on to the cloud or Claude. **Claude som worker efter fejl** (Claude as worker after failures): Aldrig, 2–5 (never, 2–5; default 3); after that many failed attempts the next attempt runs on Claude Code on your subscription. **Gem kørsel** (save run) saves them all, and they are used from the next task.
- **Cloud-modelpulje** (cloud model pool) – the cloud models the orchestrator picks from for cloud tasks. Each model shows its provider, state (**klar**, **langsom** or **nede** – ready, slow or down), test score, speed and, when down, the error; **▲ ▼** move it and **✕** removes it. Add one with a provider (**NVIDIA (gratis)** – free –, **Gemini (gratis kvote)** – free quota –, **OpenCode Go (abonnement)** – subscription – or **DeepSeek (betalt)** – paid) and a model name, press **Tilføj** (add), and save with **Gem pulje** (save pool). For each cloud task the orchestrator takes the best: models that are not down first, by test score rounded to the nearest 5 points, a model that costs nothing extra (NVIDIA, Gemini or OpenCode Go) before paid DeepSeek at equal score; a failing model is skipped for 30 minutes, and a slow model is used last. At most 20 models; an empty list (or all down) uses the selected cloud model.
- **Workerens faste regler** (the worker's fixed rules) – the rules as they are written in the code. `{CTX}` is the worker's context window, `{USABLE}` about 70 % of it; the orchestrator inserts the real numbers.
- **Prompt for et worker-forsøg** (prompt of a worker attempt) – the latest saved worker prompts, one per attempt (each attempt starts with a fresh, empty context). Each attempt also shows which worker and model it got, and a **⇄ model skiftet** (model switched) tag if the model changed since the previous attempt. Tap one to see the exact prompt it got and the details of the attempt: worker, model, context size, fresh empty context, whether it follows a failure, and what the model switched from. On a wide screen the prompt opens beside the list.

- **Craft Anything til workeren** – Til or Fra (default: Fra, but Til in new reverse engineering projects, not for Amiga programs): gives the worker (dsh or Claude, not Hermes) Craft Anything's reading tools for finished programs, only files in the project folder; adds about 4,300 tokens to every model call.

### Reviews
The **⭐ Reviews** tab lists the worker models' scores across all projects. At the top, one button per model shows its average (green from 8, amber from 5, red below) and how many times it was judged; tap one to see only that model's reviews. A dropdown filters by project, and **Kun under 6** (only under 6) shows the low scores alone. Below, every review is listed newest first with its score out of 10, model, project, milestone and date, the review text, up to four plus and minus points, and the counted facts behind it. The average at the top uses only the best-backed score a model has: judged with a review, otherwise judged, otherwise calculated.

### Dokumentation
A file tree on the left and a reader on the right. The tree lists the documentation files of the shown project, its wiki copy in `.wiki-cache`, the orchestrator's own documentation and its wiki copy: Markdown (`.md`, `.markdown`) and reStructuredText, plus `README`, `LICENSE`, `CHANGELOG`, `HANDOVER` and the like (also as `.txt`). Git-ignored files, folders such as `node_modules` and hidden files are left out.

- The field **Find en fil …** (find a file) filters by path, and **⇕** folds or unfolds all folders.
- Pick a file to read it: Markdown is shown formatted with headings, lists, tables, code blocks, task lists and images; other doc files as plain text. A link to another listed document opens it, a heading link jumps down the page, and external links open in a new tab. The header shows the file's modified time and size.
- The tab remembers the last file you opened. The first time, it picks `README.da.md`, `README.md` or `HANDOVER.md` from the project if one exists, otherwise the first listed file.
- The tab is shown on every screen except a phone.
- Only the listed documentation files can be read – not source code, settings or keys. A document over 2 MB is shown cut at the start with a note, and images over 15 MB are not shown.

### Crew
The **👾 Crew** tab shows a profile for each of the three characters that play the worker's
subagents: **BitCruncher**, **J-Rod** and **Boo**. It is only for fun: nothing in a profile
changes what a subagent does or is told.

- With the dsh worker, the tab also has switches for the scout before big tasks, **🧩 Spejder før store opgaver**, and for the worker's own subagents, **🤝 Workerens egne subagenter**. The scout switch: on, a helper finds the places in the code before the worker starts on a task whose files hold at least 50 KB of text; off, the worker starts at once and finds the places itself. The subagent switch: on, the worker may send out helpers itself; off, it gets no subagent tools and the rule about them is not in its prompt. The scout has its own switch. The choices are saved at once and used from the next task, and the switches are hidden with another worker.
- A card shows the character, its level and title, how many times it has been at work
  (`Har været på arbejde N gange` – has been at work N times), a bar toward the next level (a
  level takes 3, 17, 47, 96 … solved tasks), a motto, a short bio and a few facts – and, when
  it is at work right now, the subagent's task and its tool call.
- The numbers are shared by all projects and kept in `crew.json` in the orchestrator folder
  (not in git): solved and failed tasks (a subagent that answers "intet svar" – no answer – or
  never comes back counts as failed), files opened, searches, tokens written, how many times
  it has been at work, how many times the guard caught it wanting more than to read and
  search, tasks taken between midnight and 5, the fastest solved task, and the latest task
  with project and time.
- A subagent gets one of the free characters at random, and keeps its character when it goes
  on ("fortsætter"). Each character has its own numbers, so they differ. At most three
  subagents have a character at once; a fourth gets none. The character's name is written on every row of the subagent in the
  log, and the first and last also say `agent · <name>`, so the log, the bottom bar and the numbers agree.
- Each character has badges: seven shared ones (the first solved task, a task between
  midnight and 5, a task in at most 15 seconds, all three at work at once, caught by the guard,
  250 files opened, 100 solved tasks) and one of its own (BitCruncher: 65,536 tokens written;
  J-Rod: 51 solved tasks; Boo: 13 solved tasks). An earned badge is in colour; the others are
  greyed out, and hover or tap shows how to get it.
- When a character rises to a new level, a toast says so.
- On the phone **Crew** is one of the tabs in the bottom bar; you can also tap a character in
  Hjem or in the log to open its profile.

### Settings
Settings are opened from **Mere**: **System og forbrug** (system and usage), **Indstillinger**
(run) and **Modeller og test** (models and test) show each part.

The planner and the worker (with their models) are chosen with the two pills at the top of
the page; both are also set under ⚙. The three fields at the top of ⚙ (planner, worker and
cloud) are buttons too, which open the picker: the planner button lists all local models, the
worker button shows the cloud model with "cloud only", and the cloud button chooses when the
cloud is used and which cloud model (with Claude as the worker: reviews only). Unsaved changes
in the form stay. Under ⚙ you pick the planner (DeepSeek, Claude, NVIDIA,
Gemini, OpenCode Go or local) and the Claude model for the planner (Opus, Sonnet or Haiku; default is the model Claude
Code uses itself), the worker (dsh, Hermes or Claude,
and for Claude Opus or Haiku), the cloud worker (on / off / cloud only) and its provider, the
local model for Hermes (Qwen4 35B · 64k by default), the cloud worker's model, the planner model for DeepSeek and for a
local model, planner thinking, worker thinking, max ☁ tasks per milestone, reviews, the scout before big tasks, worker timeout and
when a long task pushes. Then press **Gem** (save).

The cloud worker's provider is DeepSeek, NVIDIA NIM, Google Gemini or OpenCode Go. The planner has its own
choice (DeepSeek, NVIDIA, Gemini, OpenCode Go, Claude or local), both under ⚙ and in the planner pill at
the top while a project runs. With NVIDIA the planner model comes from the NVIDIA models
(Nemotron 3.5 Super 120B by default); with Gemini it comes from the Gemini models (Gemini 3.8
Flash by default), which have a free quota with limits per minute and per day. With Claude it
runs via the Claude Code CLI on your subscription, and you can pick Opus, Sonnet or Haiku
under **Claude-model som planlægger** (default: the model Claude Code uses itself). With
Claude as the worker for every task, DeepSeek is only used for reviews. Milestone and failure
reviews use DeepSeek by default; under **Hvem gennemgår milepælen**, **Hvem hjælper, når en
test fejler**, **Hvem er dommer for vagten** and **Karakter til workeren** each job can be
given a model of its own, and **Test-review-model (DeepSeek)** picks the DeepSeek model for
the test review. These choices are saved at once. Under **Hvem laver test- og rapport-review**
you can choose Claude, NVIDIA, Gemini, OpenCode Go or a local model instead, and a local one also works
with `--no-cloud`. The failed-test reviewer cannot be local. Claude runs on your subscription
(Opus, Sonnet or Haiku), and DeepSeek takes over when it does not answer. Gemini waits at
the minute limit and falls back to DeepSeek when it is down or the day's quota is used up,
unless `ORCH_NO_FALLBACK` is set. Under ⚙ → Kontrol, **Vagten afgør klare sager selv** (the
guard settles clear cases itself) is on by default and can be turned off so the guard always
asks you. Under ⚙ you can also choose after how many failed attempts (0, 2–5; default 3)
Claude Code takes over as worker; it uses the model chosen under **Claude-model som
planlægger**. The cloud model list follows the chosen provider (NVIDIA: 4 models, including
Nemotron 3.5 Super 120B and Nemotron 3 Ultra 550B A55B; Gemini: 6 models; OpenCode Go: 6
models, including `deepseek-v4.1-flash`),
and the default follows it too; a model saved from another provider before a switch is not
used.

**Planlægger-tænkning** (planner thinking) chooses how much the planner thinks when it plans a
milestone: Fra, Lav, Mellem, Høj or Maks (standard: the model's own default). It works with
DeepSeek, Claude, NVIDIA, Gemini, OpenCode Go and local models. A model without the level gets the nearest
one, and if the provider refuses it, the model's own default is used. 💭 on the model list shows
what each model can be set to.

**Worker-tænkning** (worker thinking) chooses how much the worker thinks: Fra, Lav, Mellem, Høj
or Maks (default: the model's own default). It works with local models (Ollama, Strata, Hermes),
Claude Code and the cloud models. A model without the level uses its nearest one, and if the
server refuses it, the worker asks again without it. Turning it down does not apply to hard
tasks handed on to the cloud or Claude.

- Presets: **Kun lokalt** (local only), **Standard**, **Maks kvalitet** (max quality). They also set the planner; **Maks kvalitet** also sets planner and worker thinking to Maks (max).
- The model picker shows context size, parameters, size on disk, whether the model is in
  memory, an estimate of how much of it fits on the GPU, and measured pass rate and speed.
  Model names are shown in a readable form, e.g. **Qwen4 35B · 64k**; hover to see the raw name.
  For each model a **💭** badge shows what its thinking can be set to.
  If Strata is installed, its model is in the worker list with the label **⚡ egen server ·
  hurtigst på dette grafikkort** (own server · fastest on this graphics card).
- Saved in `<project>/.orch/settings.json` (not in git). The orchestrator notices the change
  between two tasks and restarts itself with it; the running task finishes first. Settings on
  the page win over `run` flags. "Nulstil" resets to defaults.
- **Dagsbudget** (daily DeepSeek budget) – see [Cloud Worker and Reviews](Cloud-Worker-and-Reviews#daily-budget).
- **🧭 Stående instrukser** (standing instructions) – your own rules for the planner, e.g. "use only the standard library" or "keep task texts short". They are included in the planner's context at every new milestone. Saved in `<project>/.orch/USER_NOTE.txt` (not in git); empty = none.
- Cards for **system** (GPU, VRAM, RAM, loaded models – including a loaded Strata model,
  which is released after 10 minutes without use and has its own **⏏ Frigiv** button – and with
  DeepSeek the account balance, and with an OpenCode Go key how much of the Go limits (5
  hours, week, month) is used),
  **models in
  practice** (pass rate, tokens/s, cost per task – counted from the logs, and each model's ⭐
  worker score with a foldable list of its scores and reviews per milestone), **🧪 model test**
  (test a model on fixed tasks, queue several models and compare them on a leaderboard – see
  [Model Test](Model-Test)), **⚡ speed test** (see [Speed test](#speed-test)),
  **DeepSeek spend** (today, month, per milestone, per project) and **push** choices.
- **🔥 Hold varm 30 min / Frigiv** next to local models loads a model into memory ahead of time
  (so the first task doesn't wait for it to load) or frees the GPU again. For Strata, Hold varm
  starts Strata and Frigiv makes it let go of the graphics card. While a run uses a
  local model you're asked to confirm, since loading another model could push it out.

### Speed test

Under ⚙, below the model test, the **⚡ Hvor hurtig er modellen nu?** (how fast is the model
right now?) card tests one model right now. Pick a model (free NVIDIA, free-quota Google
Gemini, OpenCode Go or paid DeepSeek) and press **⚡ Test nu** (test now): it sends the same text task 3
times and measures tokens per
second. While the test runs the card shows a spinning wheel, the clock and the model's name,
and which run it is on; **⛔ Stop** stops it. If the model gives no answer within 90 seconds
the test stops by itself. The result shows tokens/s, how long the first word took and each
run – and whether it is faster (▲ from 15 %) or slower (▼) than usual, i.e. the average of
the model's up to 20 good runs before this test. An error is shown in plain words, e.g.
*Svarer ikke (ventede 90 sekunder)* (no answer, waited 90 s) or *For mange kald lige nu
(429)* (too many calls right now). If the model has been measured on several days, a few bars
show the average per day. While another test runs you can see it and test this model when it
is done; the model list shows each model's latest result, and the same speed is shown next to
the model in the planner and worker picker at the top of the page.

A checkbox in the card tests all the free NVIDIA models every 8 hours while the web page runs.
It is off from the start, and under the checkbox it says when the next test starts. The test
takes 5–20 minutes and needs the PC to be on. A full test you start yourself counts too, so
the next automatic test is 8 hours later. If a model test or another speed test is running,
it waits. Turning the checkbox off keeps the time it last tested.

The **⚡ Hastighedstest af flere modeller** (speed test of several models) card below measures
how fast models write. Tick the cloud models (DeepSeek Flash, the NVIDIA models, the Gemini
models and the OpenCode Go models; the Gemini models are ticked off from the start, since their free quota is small)
and/or pick a local Ollama model, choose 1, 2, 3 or 5 runs per model and press **⚡ Start hastighedstest**
(start speed test). Each model gets the same text task with no tools and no grading. The
result list shows the average tokens/s and reply time per model (the last 20 runs each) with
a bar, the number of runs and any errors. **⛔ Stop hastighedstesten** (stop the speed test)
stops it. A model that gives no answer within 90 seconds counts as a failed run and its
remaining runs are skipped, so a dead endpoint doesn't hold up the others. It's best run
while the model test isn't using the same models. The same runs from the command line with
`speed_test.py` (see [Commands](Commands#speed_testpy-speed-test)).

## Questions

When the orchestrator needs you, a sheet slides up with a header that depends on the
question type (approve new milestone, milestone done, stuck, suspicious change …):

- One button per answer, each with a line explaining what it will do. Stop needs two taps.
- When the question is that a milestone is done, the full worker score card for it (score,
  review and plus/minus) is shown above the answer field.
- "📋 Hvad skete der" (what happened) – the log lines before the question.
- "🧾 Ændringer" (changes) – the git diff in question.
- A text field for your own answer (with suggestions, recent answers and dictation), which
  for a milestone means corrections to the plan.
- The sheet can be minimised to a pill and answered later. The tab title gets a ❓.
- **🧭 Spørg planlæggeren, hvad du skal svare** (ask the planner what to answer) sends the
  question, the task, the log and the latest changes to the planner. It explains what the
  question is about, recommends an answer and marks that button with 🧭 anbefalet
  (recommended); a written answer it suggests can be put into the answer field. It never
  answers for you. Anything you typed in the answer field is included. For a task that passed
  without changes you can also write a message to the worker, which then tries again with it.

- On a suspicious change, a judge (the planner, or Claude when the planner is local) may
  already have settled it or given a recommendation. **🔬 Send til Claude for analyse** asks the
  judge for a recommendation; if it suggests sending it back, **📨 Send Claudes besked til
  workeren** appears.
  See [Safety and the Cheat Guard](Safety-and-the-Cheat-Guard#your-answer).

The answer goes the same way as the `svar` command. You can also answer straight from the
push notification – see [Push Notifications](Push-Notifications#answering-from-the-notification).

## Several projects

Tap the project name at the top ("MyProject ▾"):

- **Status** per project: 🟢 running, ❓ waiting for you, ⏸ pausing after the task, ⏹ stopped,
  plus milestone, progress and when it was last active.
- **👁 Vis** (show) – view that project in all tabs. ⚙ settings apply to the project you view.
- **▶ Start** – starts `run` on that project in a new window on the PC. If another project is
  running, the sheet offers only to pause the other first; the new one then starts by itself
  when the running task is committed ("⏳ X starts after Y"; **✕ Fortryd kø** cancels). Only
  one project runs at a time.
- **⏸ Pause / ▶ Fortryd pause** – pause or un-pause the selected project. On the phone the button reads **⏹ Stop** and **▶ Fortryd stop**, and the badge says **⏹ stop efter opgaven** (stop after the task); the computer says Pause.
- **➕ Kø** (queue) – put a stopped project in line; it starts by itself when the running one
  stops, and only when no other project runs. **⬆** moves it up, **✕ Ud af køen** takes it
  out. The queue is shown under the name.
- **🗑 Slet** (delete) – on a stopped project that is not queued: remove it from the list, or
  also move its folder to the Recycle Bin. Removing it from the list leaves the files; the
  project comes back the next time it is run. Before the folder is deleted the sheet shows its
  path, file count and size, and warns about uncommitted changes, unpushed commits and no copy
  in git's remotes. A folder that holds the orchestrator, the user profile, one of Windows' own
  folders or another project is never deleted from here. Deleting the folder needs a second
  tap.
- **➕ Tilføj projekt** (add project) – at the top of the project picker. Pick **📁 Fra computeren** (from the computer) and a folder: a folder that already has a plan (`.orch/plan.json`) goes on the list as it is; any other folder gets a plan with the goal you write (up to 100,000 characters), and becomes a git project if it is not one. Its files are then committed once on the PC (at most 5,000 files and 500 MB; without a `.gitignore` one is written that keeps `node_modules/`, `__pycache__/`, `.venv/`, `venv/`, `.env`, `.env.*`, `*.pem` and `*.key` out). In an existing git project only `.gitignore` and `.orch/plan.json` are committed; your own changes are not touched. Pick **🐙 Fra din GitHub** (from your GitHub) to list your own repositories (newest first, with search) and download one to its own folder under a folder you choose (next to the orchestrator by default): a repository already on the list is shown as such, and one already on the PC is opened instead of downloaded. A download shows its progress and goes on if you close the sheet. This needs GitHub CLI (`gh`) installed and signed in (`gh auth login`). A folder that becomes a git project is committed on the PC only; nothing is sent to GitHub. When the project is on the list you can open it or start it at once.

If another project than the one shown is running or waiting for an answer, a bar above the
tabs says so, e.g. **🟢 <name> kører** (running) or **❓ <name> venter på dit svar** (waiting
for your answer), with **👁 Vis** (show). One tap switches to that project. A run started in
another browser does not change which project this browser shows.

At the top of the project picker are **➕ Tilføj projekt** (add project; see above) and
**🔬 Reverse engineer et program** (reverse engineer a program). The reverse engineering sheet opens where you pick one or more program files (up to 20; Ctrl+click;
they must be of the same kind), write what you want to know,
optionally name the project, pick a working folder under **Arbejdsmappe** (each analysis gets
its own subfolder there), choose the planner under **Planlægger** (DeepSeek, Claude with Opus,
Sonnet or Haiku, an NVIDIA model, a Gemini model or the local model), choose the worker under
**Worker** (DeepSeek Flash, Claude with Opus or Haiku, an NVIDIA model, a Gemini model or a
local model) and tick
**Brug kun den lokale model** (use the local model only, so no code goes to the cloud; it
locks the planner to the local model and lists only local models for the worker). The file
type decides the tools, and a missing tool has a
**⬇ Hent** (fetch) button; **📂 Browse** opens the file dialog on the PC itself, while from
another device a file browser opens in the page, or you pick one or more files from the device's own
storage and they are sent one after another in pieces of 4 MB with a progress bar. The programs are only read, never started or installed. The
job runs in the background on the PC, so you can close the sheet; when it is done, start the
analysis from the sheet. See [Reverse Engineering](Reverse-Engineering).

The header always shows the project you are looking at; if the running project changes, the
page reloads itself so name, log and questions match.

A project is listed once you run `init` or `run` on it (`projects.json`, not in git).

## The shared, always-on page

The page also runs in the background (`pythonw.exe`, no window) and shows all projects when
nothing is running. `autostart.ps1` starts it when you log in to Windows, and makes a task in
Windows' Task Scheduler that starts it again within a minute if it closes. The page then does
not belong to the program that started it, and stays up when that program ends. `web --stop`
keeps it stopped until you start it yourself; `web --restart` starts it again without touching
the projects that are running. If a `run` already
owns the port, the shared page waits and takes over when the run ends. It can only start
`orchestrator.py run` on listed projects, and only with the key.

Because it has no window, its output goes to `web-service.log` in the orchestrator folder:
a line when it starts (*Fælles webside starter (pid …, port …) …* – shared web page starting)
and *Websiden stopper.* (the web page stops) when it stops. That makes it possible to see why
it stopped.

## Good to know

- **Swipe sideways** – on the phone, a swipe left switches to the next tab and right to the previous one; the first and last tab are the ends. Code blocks and tables that scroll sideways themselves, text fields, selected text and the screen's edges do not switch tabs.
- **🎤 Dictation** – every free text field on the page has a microphone: press 🎤, speak Danish, and press ■ to stop. It uses the browser's own speech recognition (Chrome, Edge or Safari; needs https or localhost), and the browser may send the sound to its maker. The text is inserted at the cursor, and dictation stops by itself when the field is sent, changed or hidden. If the browser refuses the microphone, a short explanation is shown.
- The page reloads itself when `webview.py` changes (it waits if you're typing or have
  unsaved settings) and keeps the tab you were on.
- `ORCH_WEB=0` turns the page off, `ORCH_WEB_PORT` changes the port, and
  `ORCH_WEB_HOST=127.0.0.1` hides it from the home network (use with `tailscale serve`).
- It reads `.orch/logs/orchestrator.log` (a copy of the console), `.orch/QUESTION.json`,
  `.orch/RUN.json` and `.orch/STOPPED.json` (why and when the last run stopped).
