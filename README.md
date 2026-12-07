# Oathe

**Coordination and trust for teams that already run their own AI agents.**

Everyone on a team already runs their own agents. [Oathe Handoff](https://oathe.ai/handoff/) (`@oathe/oathe`) keeps that work from splitting across people and harnesses. It is open source and runs on your machine.

Your agent takes a task, and we record who owns it and what done means. Connect your organization, whether you run Oathe Handoff yourself or use [Oathe Cloud](https://oathe.ai/cloud/):

```bash
oathe connect --org <organization name>
```

Then tell your agent to send it to a teammate, and they get Accept or Reject. When their part is done, the work comes back checked, and you pick it up. The same task also moves between the agents you already run, for example from Claude Code to Codex. Assistants that work for you around the clock, like Grok Bot or Muse, can get an Oathe login and take and hand back tasks the same way.

![A task moving between the agents you already run, for example Claude Code to Codex.](assets/oathe-hero.png)

A task moving between the agents you already run, for example Claude Code to Codex.

<img width="800" height="519" alt="A task moving between the agents you already run, picking up a ChatGPT app task in Claude Code." src="https://github.com/user-attachments/assets/be275ab6-ea90-412a-8cea-0eb4f8f17eac" />

A task moving between the agents you already run, picking up a ChatGPT app task in Claude Code.

[Oathe Cloud](https://oathe.ai/cloud/) is hosted Oathe Handoff. At capacity: you can register for the [waitlist](https://oathe.ai/cloud/). Oathe Scan Premium subscribers get priority access.

[![CI](https://github.com/oathe-ai/oathe/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/oathe-ai/oathe/actions/workflows/ci.yml) [![License](https://img.shields.io/badge/license-Apache--2.0-green.svg)](LICENSE) [![Discord](https://img.shields.io/badge/discord-join-5865F2?logo=discord&logoColor=white)](https://discord.gg/sjrdWEj4W8)

## Quickstart

You need Node 22.13 or newer and a running Postgres.

```bash
npm install -g @oathe/oathe@latest
oathe init          # once per machine, from anywhere: local database up (createdb + schema),
                    # every detected agent pre-selected — space toggles, Enter installs

cd your-project
claude              # a normal session — the board is in it; nothing auto-resumes
```

Ctrl-C anytime. Open `codex` in the same folder and it's the same task list.
When a session dies, continue reopens the task where it lived in your default agent. On macOS,
init also adds a small bar at the top of your screen. It shows verdicts, and a click shows
your tasks (`oathe notch --welcome` replays its tour).

What Oathe reads, stores, and sends: [docs/PRIVACY.md](docs/PRIVACY.md). The full
technical reference: [docs/PACKAGE.md](docs/PACKAGE.md).

## What gets saved

Most agent tools save a transcript when a session ends. That stops helping once a task takes more than one session, or more than one person. We save the task itself:

| Saved | Why it matters |
| --- | --- |
| The task and who owns it | The next agent continues *assigned work*, not the last sentence someone typed |
| Progress and evidence | We compare what an agent did with what it said it did |
| What done means | Written down before an agent starts, so it can't quietly change |

If a session dies, the task, its progress notes and its evidence are still on your task list for whichever agent takes over. We don't try to recover an agent's hidden reasoning.

## How a handoff works

```text
task taken
  → attempt 1 (Claude Code) works in a scoped workspace
  → progress note · progress note · progress note
  → attempt 1 dies (crash, kill, rate limit, closed laptop)
  → task survives, still owned
  → attempt 2 (Codex) picks the task up from your task list: goal, progress, evidence
  → attempt 2 inspects the diff and reruns the test before trusting anything
  → work finishes; the agent files what it did and the evidence
  → a checker that didn't write the code verifies the agent did what it says
  → only then does the task count as done
```

Two rules:

1. **A task outlives the agent working on it.** If that agent dies, a new one takes over.
2. **No agent grades its own homework.** An agent says it's done, and a different agent checks before the task counts as finished.

## What Oathe is not

- **Not an agent.** Claude Code, Codex, OpenClaw and friends keep their own prompts, tools, subagents, and UX. We don't replace them.
- **Not a model router.** Routers pick where a turn runs. We keep track of what work exists, what already happened, and what would finish it.
- **Not transcript sync.** No copying hidden state between vendors.
- **Not a sandbox.** Oathe bounds and attributes attempt processes; compose it with your agent tool's sandbox or VM isolation for filesystem security.
- **Not a memory product.** We don't copy your conversation.

## Status

Teammate handoff is live. [Oathe Cloud](https://oathe.ai/cloud/) is hosted Oathe Handoff. At capacity: you can register for the [waitlist](https://oathe.ai/cloud/).

- **Working:** tasks that survive a dead session (the next session opens on them), checks by a different agent, handoff between agents with `continue` (same task list, either agent), teammate handoff, workspace checkpoints, and no double sends on a retry.
- **Designed:** the reliability benchmark, per-harness drift monitors (docs, install, and live lanes, proven on a developer machine against Claude Code, Codex, and Cursor; the scheduled workflows run in this repository).
- **Planned:** automatic pickup of interrupted work, third-party conformance.

## Under the hood

A small package plus a Postgres schema. Postgres enforces the rules that keep work safe, so no caller can route around them. A task has one current attempt. A side effect is recorded before it runs. A task counts as done only after a check. Adapters for each agent tool are thin.

## CLI and MCP

Your agent takes work in a session through the `oathe_*` tools. You can do the same from a terminal:

```bash
oathe claim fix-login "users can sign in again"
oathe note  fix-login "found the stale token check"
oathe done  fix-login "guard rewritten, test added" src/auth.test.js
oathe verify fix-login   # a different engine checks it against your recorded session
oathe ls                 # your task list; `oathe uninstall` removes exactly what init recorded
```

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Substantial changes begin with a design issue. The most valuable first contribution is a reproducible failure-and-recovery scenario — if we say a failure mode is handled, the repository should prove it.

Governance is in [GOVERNANCE.md](GOVERNANCE.md). Report security issues privately per [SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE)
