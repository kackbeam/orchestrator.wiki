[Dansk](Home-da)

# Orchestrator wiki

**Orchestrator** is a "taskmaster" for AI coding agents. You write a goal for a project; the
orchestrator splits it into milestones and small tasks, hands each task to a coding agent
with a fresh, empty context, runs the task's test itself, commits when the test passes, and
asks you at every milestone. It is built to run for hours unattended – overnight, on a local
model (Ollama), in the cloud (DeepSeek) or a mix – while you follow along from your phone.

![The web view on a computer](https://github.com/kackbeam/orchestrator/raw/main/docs/screenshots/desktop-plan.png)

> The program's interface and its full manual (`BRUG.md`) are in Danish. This wiki is the
> English documentation. Short overviews: [README (English)](https://github.com/kackbeam/orchestrator/blob/main/README.md) ·
> [README (dansk)](https://github.com/kackbeam/orchestrator/blob/main/README.da.md).

## Start here

| Page | What you'll find |
|---|---|
| [Installation](Installation) | Requirements, worker and planner setup, API keys |
| [Getting Started](Getting-Started) | Your first project, from goal file to the first approved milestone |
| [Writing a Goal File](Writing-a-Goal-File) | How to write a goal the planner can turn into good milestones |
| [How It Works](How-It-Works) | The planning loop, retries, escalation and everything that happens between tasks |
| [Commands](Commands) | Every command and flag |

## Using it day to day

| Page | What you'll find |
|---|---|
| [Web View](Web-View) | Log, Live, Plan, Settings, answering questions, several projects |
| [Remote Access with Tailscale](Remote-Access-with-Tailscale) | Reaching the web view from your phone anywhere, also with another VPN such as Mullvad |
| [Push Notifications](Push-Notifications) | ntfy setup, which events push, quiet hours |
| [Live View and Monitoring](Live-View-and-Monitoring) | Watching the model think and write, in the terminal and in the browser |
| [Model Test](Model-Test) | Score planner and worker models on the same tasks and compare them on a leaderboard |
| [Reverse Engineering](Reverse-Engineering) | Turn a program file into an analysis project, with tools fetched on request and the evidence checked |

## Under the hood

| Page | What you'll find |
|---|---|
| [Cloud Worker and Reviews](Cloud-Worker-and-Reviews) | When the cloud worker takes over, cloud-only mode, test and milestone reviews, cost |
| [Safety and the Cheat Guard](Safety-and-the-Cheat-Guard) | Why the model can't fake a pass, and what makes the orchestrator stop and ask |
| [Sandbox, Test Bridge and Image Tool](Sandbox-Test-Bridge-and-Image-Tool) | What the worker may run, and how it gets browser tests and screenshots |
| [Configuration](Configuration) | All environment variables and web settings |
| [Troubleshooting](Troubleshooting) | Common problems and what to do |

## The idea in one picture

```mermaid
flowchart LR
    G[Goal file] --> P[Planner<br/>knows the goal,<br/>writes no code]
    P -->|one milestone| Y{You approve}
    Y --> W[Worker<br/>one small task,<br/>empty context]
    W --> T[Orchestrator runs<br/>the task's test]
    T -->|pass| C[Review + commit]
    T -->|fail| W
    C -->|milestone done| P
```

The model never decides whether a task is done – the test does, and the orchestrator runs it.
