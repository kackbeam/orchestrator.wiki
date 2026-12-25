[Dansk](Sandbox-Test-Bridge-and-Image-Tool-da)

# Sandbox, Test Bridge and Image Tool

## The sandbox

dsh workers run sandboxed (`workspace-write`). They can read and edit the project and run
ordinary commands, but browsers (Edge/Chrome, also headless), emulators and programs with a
window can't start, and some system writes (e.g. the Windows registry) are denied. The tests
the orchestrator runs itself are **not** sandboxed.

## Test bridge: running the task's test outside the sandbox

So the worker can still check its work with e.g. a browser test, it can ask the orchestrator
to run **the task's own test** outside the sandbox while it works:

```powershell
python .orch\logs\bridge\koer_test.py
```

- Only the test command the planner wrote is run. The worker can't send other commands through.
  With `ORCH_TEST_ALLOW` set (e.g. `python,node`), a test that starts another program is
  refused; empty = all programs allowed.
- The main window shows `⇄ worker bad om testkørsel uden sandkasse (#1)` (worker asked for a
  test run outside the sandbox), and that the worker waits for the test result, up to 30
  minutes. While it waits, the heartbeat in the log says for how long:
  `worker arbejder ... 12 min · venter på testresultat · 2 min af op til 30 min` (waiting for
  the test result, 2 min of up to 30 min), and `venter på review af testen · 2 min` (waiting
  for the review of the test) while the test review runs.
- At most `ORCH_BRIDGE_MAX_RUNS` (20) runs per attempt. The helper waits
  `ORCH_BRIDGE_WAIT_S` (540 s); if the test takes longer it exits with code 3 and prints a
  `--vent` (wait) command to pick up the result.
- The helper gives a sign of life while it waits. If the worker has stopped waiting for the
  running test (its helper was stopped or gave up waiting) and asks for a new one, the old test
  is stopped so the new one doesn't wait behind it; if nothing in the project changed since it
  started, the running test answers the new request instead. Without a new request the test runs
  to the end, so its result can still be picked up with `--vent`.
- If the test passes, the test review runs at once while the worker is still on the task; if it
  finds important problems, the helper exits with code 4 and prints them, so the worker can fix
  the test and run again.
- If a bridge run fails, a cloud model may add its guess at the cause
  ([fail reviews](Cloud-Worker-and-Reviews#reviews-of-failed-tests)).
- Logs: `.orch\logs\<task>-<attempt>.bridge<N>.txt`.
- **Reuse as the final test.** If the worker's last bridge run passed and nothing in the project changed since (same HEAD and same changed files, apart from `.orch/logs`), the orchestrator's final test reuses that run instead of running the test again. If files changed while the test ran and the worker did anything but read, wait or ask for the test meanwhile, the run is not reused: the worker may have edited what the test had already used. Files the test itself writes while the worker waits cost no extra run. A task that failed earlier still gets its extra run. Off with `ORCH_TEST_REUSE=0`.

> **Temporary folders** in the project's code should live under `.tmp\` (made with
> `os.makedirs`), not `tempfile.mkdtemp`, which creates a locked folder the sandbox can't use.

## Image tool: describing screenshots and video

The worker models (Qwen, DeepSeek) can't see images. So the worker can run:

```powershell
python .orch\logs\bridge\se_billede.py <file> "<question>"
```

e.g. on a screenshot or a video from a test. The orchestrator sends the image – or a video as
single frames – to a vision model and returns a text description: all text verbatim, layout
and colours, whether the image looks black, empty or wrong, and for a video what happens and
changes over time (the sound is not heard).

| | |
|---|---|
| Model | Chosen on the Orchestrator tab under **👁 Billeder og video** (for all projects, from the next lookup): Qwen4 35B (`qwen4-35b-64k`, the default) or Qwen 2.5 VL 7B (`qwen2.5vl:7b`). `ORCH_VISION_MODEL` overrides the choice. A model Ollama hasn't pulled can't be picked. |
| Small model | Qwen 2.5 VL 7B is small enough to sit beside the worker's model: it runs on the graphics card when it is free, otherwise on the CPU; with the cloud worker and no Strata model loaded it keeps the graphics card free for the worker. |
| Already loaded | If Ollama already holds a Qwen4 variant (e.g. the worker's own), that one answers as it is. |
| Strata | If no Qwen4 is loaded and Strata holds the graphics card, Strata lets go of it while the model answers and starts again afterwards. If Strata is still writing, the tool says the model can't be loaded now and to try again in a moment. |
| Video | mp4, webm, mov, avi and mkv are read as `ORCH_VIDEO_FRAMES` (8) single frames spread over the video, first and last included, without sound. Needs OpenCV (`pip install opencv-python-headless`). |
| Limits | Only files inside the project; an image at most 25 MB and a video at most 500 MB; at most `ORCH_VISION_MAX` (15) files per attempt. |
| Log line | `👁 billede <file> beskrevet af <model> (N s) #<id>` (or `video` instead of `billede`); the id names the kept copy |
| Kept copy | A copy of what the model saw is kept in `.orch/logs/vision` (the newest 200 per project) with the question and the answer, so it stays when the project's file is overwritten or deleted. In the Log tab, click the 👁 line to see it. An older line has no copy and shows the project's file as it is now. |

A model that only reads images (`qwen2.5vl:7b`) is not offered as a planner or worker in the model lists.

The description can be wrong in details. The test still decides whether the task passed.
