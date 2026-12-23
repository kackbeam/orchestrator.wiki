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
  test run outside the sandbox).
- At most `ORCH_BRIDGE_MAX_RUNS` (20) runs per attempt. The helper waits
  `ORCH_BRIDGE_WAIT_S` (540 s); if the test takes longer it exits with code 3 and prints a
  `--vent` (wait) command to pick up the result.
- If the test passes, the test review runs at once while the worker is still on the task; if it
  finds important problems, the helper exits with code 4 and prints them, so the worker can fix
  the test and run again.
- If a bridge run fails, a cloud model may add its guess at the cause
  ([fail reviews](Cloud-Worker-and-Reviews#reviews-of-failed-tests)).
- Logs: `.orch\logs\<task>-<attempt>.bridge<N>.txt`.
- **Reuse as the final test.** If the worker's last bridge run passed and nothing in the project changed since (same HEAD and same changed files, apart from `.orch/logs`), the orchestrator's final test reuses that run instead of running the test again. A task that failed earlier still gets its extra run. Off with `ORCH_TEST_REUSE=0`.

> **Temporary folders** in the project's code should live under `.tmp\` (made with
> `os.makedirs`), not `tempfile.mkdtemp`, which creates a locked folder the sandbox can't use.

## Image tool: describing screenshots

The worker models (Qwen, DeepSeek) can't see images. So the worker can run:

```powershell
python .orch\logs\bridge\se_billede.py <image-file> "<question>"
```

e.g. on a screenshot from a test. The orchestrator sends the image to a small vision model and
returns a text description: all text verbatim, layout and colours, and whether the image
looks black, empty or wrong.

| | |
|---|---|
| Model | `qwen2.5vl:7b` in Ollama (5.3 GB). Change with `ORCH_VISION_MODEL`. |
| Cloud tasks | Runs on the GPU, about 4–15 s per image. |
| Local tasks | Runs on the CPU (about 1.5–2 min per image), so the local worker model can stay on the GPU and doesn't have to re-read its prompt afterwards. |
| Limits | Only files inside the project; at most `ORCH_VISION_MAX` (15) images per attempt. |
| Log line | `👁 billede <file> beskrevet af … (GPU/CPU, N s)` |

The vision model is only for the image tool; it is not offered as a planner or worker in the model lists.

The description can be wrong in details. The test still decides whether the task passed.
