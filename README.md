# Oathe

**Coordination and trust for teams that already run their own AI agents.**

Everyone on a team already runs their own agents. [Oathe Handoff](https://oathe.ai/handoff/) (`@oathe/oathe`) keeps that work from splitting across people and harnesses. It is open source and runs on your machine.

Your agent claims a task, with who owns it and what done means. Connect your organization, whether you run Oathe Handoff yourself or use [Oathe Cloud](https://oathe.ai/cloud/):

```bash
oathe connect --org <organization name>
```

Then tell your agent to send it to a teammate, and they get Accept or Reject. When their part is done, the work comes back checked, and you pick it up. The same claim also moves between the agents you already run, for example Claude Code, Codex and Cursor.

![A claim moving between the agents you already run, for example Claude Code to Codex.](assets/oathe-hero.png)

A claim moving between the agents you already run, for example Claude Code to Codex.

<img width="800" height="519" alt="A claim moving between the agents you already run, picking up a ChatGPT app task in Claude Code." src="https://github.com/user-attachments/assets/be275ab6-ea90-412a-8cea-0eb4f8f17eac" />

A claim moving between the agents you already run, picking up a ChatGPT app task in Claude Code.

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

Ctrl-C anytime. Open `codex` in the same folder and it's the same board and the same claims.
When a session dies, continue reopens the task where it lived in your default agent. On macOS,
init also adds a small bar at the top of your screen. It shows verdicts, and a click shows
your tasks (`oathe notch --welcome` replays its tour).

What Oathe reads, stores, and sends: [docs/PRIVACY.md](docs/PRIVACY.md). The full
technical reference: [docs/PACKAGE.md](docs/PACKAGE.md).

## What gets saved

most agent tools save transcripts today. 
when projects are getting bigger and bigger this is insufficient.
long-running systems are juggling so many tasks that the model loses attention.
oathe goes up a layer of abstraction:

| Saved | Why it matters |
| --- | --- |
| The task and who owns it | The next agent continues *assigned work*, not the last sentence someone typed |
| Progress and evidence | no grep, proper evidence and agent trajectory analysis to **make sure agents are DOING what they SAY they're doing** |
| The definition of done | assigned before agent work starts, so it can't quietly drift |

Model context is a cache. Attention is everything.

If a session dies, the task, its statements, and its evidence are still on the board for the next attempt. It never pretends to recover an agent's hidden reasoning.

## How a handoff works

```text
task claimed
  → attempt 1 (Claude Code) works in a scoped workspace
  → statement · statement · statement
  → attempt 1 dies (crash, kill, rate limit, closed laptop)
  → task survives, still owned
  → attempt 2 (Codex) picks the task up from the board: objective, statements, evidence
  → attempt 2 inspects the diff and reruns the test before trusting anything
  → work completes; the agent files a completion statement + evidence report.
  → a checker that didn't write the code verifies the agent did exactly what it states
  → only then is the task settled
```

Two rules carry most of the weight:

1. **tasks outlive agent processes.** Death of an executing agent just creates a new attempt. tasks are durable.
2. **No agent grades its own homework.** "Done" is a claim; verification by a non-author is what closes work.

## What Oathe is not

- **Not an agent.** Claude Code, Codex, OpenClaw and friends keep their own prompts, tools, subagents, and UX. Oathe sits underneath.
- **Not a model router.** Routers pick where a turn runs. Oathe preserves what work exists, what already happened, and what would finish it.
- **Not transcript sync.** No copying hidden state between vendors.
- **Not a sandbox.** Oathe bounds and attributes attempt processes; compose it with your agent tool's sandbox or VM isolation for filesystem security.
- **Not a memory product.** Transcripts are evidence, never the source of truth.

## Status

Teammate handoff is live. [Oathe Cloud](https://oathe.ai/cloud/) is hosted Oathe Handoff. At capacity: you can register for the [waitlist](https://oathe.ai/cloud/).

- **Working:** durable tasks and attempts, death-and-recovery (the task survives the session; the next session opens on it), non-author verification, cross-harness handoff (`continue`: same board, same claims, either harness), teammate handoff, workspace checkpoints, effect receipts.
- **Designed:** the reliability benchmark, per-harness drift monitors (docs, install, and live lanes, proven on a developer machine against Claude Code, Codex, and Cursor; the scheduled workflows run in this repository).
- **Planned:** automatic pickup of interrupted work, third-party conformance.

## Under the hood

A small package plus a Postgres schema that carries the invariants. The database is deliberately load-bearing: the rules that keep work safe (one current attempt per task, receipts before effects, verification before settlement) are enforced where no caller can route around them. Adapters for each agent tool are thin; the database is strict.

## CLI and MCP

Claim work in-session through the `oathe_*` tools (or from the terminal):

```bash
oathe claim fix-login "users can sign in again"
oathe note  fix-login "found the stale token check"
oathe done  fix-login "guard rewritten, test added" src/auth.test.js
oathe verify fix-login   # a NON-author engine judges it from your recorded session traces
oathe ls                 # the board; `oathe uninstall` removes exactly what init recorded
```

## Contributing

Start with [CONTRIBUTING.md](CONTRIBUTING.md). Substantial changes begin with a design issue. The most valuable first contribution is a reproducible failure-and-recovery scenario — if we claim a failure mode is handled, the repository should prove it.

Governance is in [GOVERNANCE.md](GOVERNANCE.md). Report security issues privately per [SECURITY.md](SECURITY.md).

## License

[Apache-2.0](LICENSE)
