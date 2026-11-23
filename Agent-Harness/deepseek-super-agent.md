---
tags: [AI, Agents, Agent-Harness, DeepSeek, Claude-Code, Router-Worker, Multi-Agent, Security]
source: https://www.youtube.com/watch?v=n2TLtU65ZtA
channel: Rob Shocks - Switch Dimension
speaker: Rob Shocks
title: "DeepSeek's Super-agent Explained (Plug it into Claude Code)"
length: ~15 min
---

# DeepSeek's Super Agent

## Overview
DeepSeek open-sourced **DSH Super Agent**, a research prototype that runs on top of **DeepSeek Harness**, their open-source agent harness. It was released on 31 October and picked up many GitHub stars within two days. It is a template for **one continuous, autonomous agent** in place of a pile of chat sessions. Rob took the design apart and rebuilt a small version that runs with **Claude Code, OpenCode, Cursor**, or any other CLI agent.

> [!quote] The manifesto
> "Sessions should be an implementation detail of the system. They shouldn't be a mental burden on its users."

**Core principle:** take as little human attention as possible.

## The Problem: Humans Are the Bottleneck
- Models have improved a lot, especially over the last 6 months, and need much less babysitting.
- Workflows still treat **one session as the unit of work**. You open a chat, give it a task, and *your brain* remembers what is in it.
- With 5 parallel sessions, **you become the router, project manager, and memory** for all of them.
- Every new agent means another tab to watch, another diff to read, and another question waiting on you. This matches Anthropic's SDLC point that **review is the bottleneck**.
- Adding MCP servers or CLIs doesn't fix this. You still unblock sessions, contexts still mix in your head, and everything stops when the laptop sleeps.

## Four Traits of the Super Agent
| Trait | Meaning |
|---|---|
| **Continuous** | The same agent wherever you talk to it |
| **Productive** | Runs tasks in parallel |
| **Proactive** | Doesn't wait to be asked |
| **Persistent** | Always on |

## Architecture: Router + Workers
```
 Triggers (chat, email, Jira, Linear, Sentry, PR comments, CI)
            │
     [Code gate: who/where? authorized?]
            │
     [Model policy check: policies written as prompts]
            │
        ┌───▼────┐   long-lived, talks to humans, never does the work,
        │ ROUTER │   no bash tool needed, light/fast model
        └───┬────┘
   ┌────────┼────────┐
 Worker   Worker   Worker   own context, full tools, one task,
   │                        strongest model, never talk to humans
   └── subscribes to its PR thread (follow-ups skip the router)

 Watchdog session: checks that each worker is making progress / hasn't drifted
```

- **Router:** long-lived and persistent. It handles every human conversation and hands out work, and never does the work itself.
- **Workers:** each gets its own context, a full toolset, one task, and the strongest model available. Workers report only to the router.
- **PR subscription:** once a worker picks up a PR, it subscribes to that thread, and follow-up comments go straight to it. Keeping the same worker alive saves **cached tokens**, because a fresh session has to reload its whole context.
- **Watchdog:** a separate session checks for stalled or drifting workers.
- Similar to Rob's earlier setup, where one "manager" bot delegates to coding agents (Claude Code / Codex / Cursor).

## Trigger-Driven, Not Prompt-Driven
- Work arrives as **triggers**: group chat messages, emails, Sentry, Jira, Linear, code review comments, and CI results. This is similar to Anthropic's `intent.md` approach of gathering intent from every channel.
- Most incoming messages are noise, so they are **filtered twice**:
  1. **Deterministic code check:** who sent it, from where, and whether they are authorized.
  2. **Model check** against policies written as prompts. Rob notes this is weaker security than he'd like.

## Acting Ahead: "Silently Reproduce and Fix"
- In DeepSeek's test policy, when a bug is reported, a worker tries to **reproduce and fix it in the background**.
- It **speaks up only once the issue is confirmed and a simple fix is found**. Otherwise it stays quiet.
- Similar to Lauren Tan's **"fix and fuzz"** approach.
- The goal is not to load humans with decisions unless they're needed.

## Benchmark: Super Agent vs. One Session + Subagents
- **Input:** ~300 messages from group chat, GitHub, and CI, of which only ~20 were real work requests.
- Tasks used a fixed-duration tool so the test measured **coordination**, not how differently non-deterministic agents solve problems. Each design ran 5 times.

| Design | Median | Slowest |
|---|---|---|
| **Super agent** (router + workers) | ~12 min | ~15.7 min |
| Single session + subagent tool | ~20 min | ~29 min |

- **The router doesn't choke under load.** Events that pile up during a turn are **batched** into the next call. Going from 1 to ~40 triggers/min, decision time *dropped* from **~6.4 s to ~1.6 s**.
- **Trade-off:** many independent sessions mean far more tokens (~23M uncached tokens per run, much more than a single session). You **trade tokens for shorter, more stable completion times**.

## Where the Human Goes
- Once the system manages sessions and context, people **move up the chain** from execution details to higher-level decisions and sign-off.
- The prototype protects your attention:
  - It acts only when an allowed person asks or a team rule allows it.
  - It speaks up only when a person needs to act or can use a result.
  - It asks **one question at a time**.
- The human doesn't disappear. Their role becomes more like **product engineering**: deciding what's worth building, setting the rules, and signing off.
- A team with a super agent watching chat, PRs, and CI is **no longer capped by how many sessions it can babysit**.

## Caveats & Security
> [!warning] Research prototype only
> - Both the router and workers run with **dangerous full access**. Run it in a **sandbox or a dedicated OS account**.
> - More input channels mean more **untrusted input**, so more exposure to **prompt injection**, malicious plugins, and bad actors feeding in instructions.

## Rob's Own Build (Claude Code / OpenCode)
He didn't install DeepSeek Harness. He had his agent **read the design docs and prompts** and build a small **TypeScript** version:
- **Watches a GitHub repo.** When an allow-listed user mentions the bot on an issue, a **code gate decides whether to act before any model runs**. This saves tokens, and nothing typed in a comment can grant permission.
- **Each request becomes a ticket** with its own **branch, git worktree, and agent session**. Follow-ups go back into the same session.
- **The agent can't post to GitHub directly.** It goes through a tiny `SA` command, and the host checks each message, keeps it short, and stamps it as written by an automated agent.
- **Agent-agnostic:** the agent is just a shell command, so swapping Claude Code for OpenCode is one line of config.
- **Security:**
  - Runs in **Docker** as a **non-root user**, with no access to the home directory or SSH keys.
  - Uses its own **GitHub bot account**. The token is scoped to **one sandbox repo**, with only repo and workflow permissions.
- **Can't merge its own work.** Finished PRs sit in a **"needs you"** panel.
- **First run:** an issue asked for a README typo fix. The agent replied once, fixed it, ran tests, and opened a PR in **~30 s for ~$0.10 using Haiku**.

## Takeaways
- For a **solo dev** with an agent already open, the gain is small, because the coding itself is the same.
- The real shift is the **mindset**: a quiet teammate running **as a service** in the background.
- It is **build-your-own, run-your-own**, so enterprises and teams can adapt the pattern to their own workflows without proprietary lock-in.

## Related
- [[Harness-engineering]]
- [[Agent-OS]]
- [[managed-agents]]
- [[agent-system-design]]
- [[software-factory]]
