---
tags: [AI, Agents, Software-Factory, Kiro, Orchestration, Code-Review, Testing, AI-Engineer]
source: https://www.youtube.com/watch?v=dhlpFrzDyoU
channel: AI Engineer
speaker: Doug Clauson (PM, Kiro / Amazon)
title: "Ship More as a Team of One with Kiro Crew"
length: ~19 min
---

# Ship More as a Team of One with Kiro Crew

## Overview
Most teams feel they aren't yet getting what AI promised. Amazon saw the same thing at first: only **1.1x–1.2x gains**. There were two reasons:
- Teams **bolted AI onto their existing process** and expected a big result.
- They only shrank the **code generation phase**, but software development is much more than writing code.

A June study of Amazon Stores teams that **changed how they worked** found a **median 4.5x** productivity gain, measured as development velocity against each team's own historical baseline. Some teams passed **10x**. Many of these teams went slower before they went faster.

The talk answers the question PMs hear most often: *"Are we doing this right?"* It walks through how the Kiro Crew team got to thousands of PRs a week.

> [!quote] Philosophy
> "If we don't use it and love it, then we don't ship it."

## Context: Kiro and Kiro Crew
- **Kiro** is an agentic development system for planning, building, and shipping with agents. It has IDE, CLI, web, and mobile clients. It supports Anthropic, OpenAI, and open-weight models.
- **Kiro Crew** is **open source** and runs many Kiro agents at once. It started inside Amazon as "MeshClaw" during the OpenClaw / personal-assistant craze. It reached ~40,000 internal developers in two months, and Kiro then extended and released it.
- **Results:** it launched externally on Aug 4. Since then a very small team has merged **~16,500 PRs**, with **3,000+ in a single week** recently. Weekly throughput moved in step changes: ~600–800, then ~1.2k, then 3k+.
- **Only ~1 in 10 PRs is a feature.** The other 90% are tests, paper-cut fixes on shipped features, and bug fixes. That is what high-velocity shipping looks like.
- The metric they actually care about is **how many sessions one developer can run at once**, not PR count.

## The Five Stages (Sessions per Person)
| Stage | What changed | Sessions/person | Wall hit |
|---|---|---|---|
| 1. Single session | One person typing back and forth with one agent | 1 | **You are the feedback loop**, so you are the bottleneck |
| 2. Parallel sessions | Same manual style, several sessions | 2–3 | Same problem: the agent is faster than you |
| 3. Memory + schedules (moved remote) | Implicit memory teaches new sessions your conventions. Schedules start work without you. **Schedules only help if the machine is on**, so they moved to always-on remote machines | 10–20 | Humans are still the **glue between sessions** |
| 4. Pipeline / assembly line | Work flows through fixed stages (not CI/CD, more like a factory line) | 20–40 | **Non-standard work**: software doesn't follow the same path every time, so humans keep restarting and replanning stuck pipelines |
| 5. Ultra Mode (orchestrator) | An **agent on top of the agents** defines the goal, starts work, watches for problems, unsticks things, judges results, and decides what's next | **50+** | Next wall: orchestrators working with orchestrators, where **governance and guardrails** matter more |

Ultra Mode is still in developer preview behind a feature flag, but the code is open source.

## Lessons Learned

### 1. Test everything
- Confidence to ship comes from **tests, not from reading every line**. You can't read everything every time, but you can test everything the same way every time.
- **Quality becomes a testing problem.** The team spends **~20% of its time on testing**.

### 2. Reviews: triage, then vote
**The problem:** a review agent whose goal is "fix every comment" loops forever. Each resubmit surfaces new comments, plus fresh comments on the code you just fixed.

**The fix:**
- **Triage comments into blocking and non-blocking.** Breaking the build blocks the merge. A variable rename doesn't; fix it later.
- **Fast gate first**: cheap, quick checks (e.g. files in the right folders) before the expensive reviewers run.
- **Six reviewers, one vote each (green or red):**
  1. Code reviewer A
  2. Code reviewer B, from a **different model family** (Anthropic vs OpenAI vs open-weight) to cover model blind spots
  3. **Design review**: does it have the right shape? (e.g. could the existing cache handle this instead of adding a new one?)
  4. **First-principles review**: does this change address the real problem?
  5. **UX review**: e.g. will a human know what to do with this new error message?
  6. **Security review**
- All green → merge. Any red → the **`prepare-PR` skill** (in the repo) tries to resolve the issues.

> [!important] They stopped reviewing code
> Humans are responsible for the **review record**, not the code. Did it follow the expected process? Did it produce the results we wanted? If not, **fix the review process**, not the PR.

### 3. Fight over-engineering: teach agents to subtract
- A dedicated role teaches agents to **remove code**, not just add it.
- The same rule applies to the **roadmap**. Saying yes is now cheap, and saying yes to everything loses **product shape**. Users get lost in the noise.

### 4. Merge isn't the end
- **Release gate**: an agent downloads the repo, installs it, runs it, and checks the **core flows** before any release.
- **Continuous security:**
  - **Hourly**: checks against security guidance
  - **Daily**: AppSec review
  - **Always on**: a pen-test agent

## Bottlenecks and Their Fixes
| Bottleneck | Fix |
|---|---|
| Your attention span (you are the feedback loop) | Get out of the loop: parallelism, memory, schedules |
| Laptop lid closes and the agent stops | Remote, always-on execution |
| Fixed-shape pipeline can't handle off-path work | Orchestrator agent (Ultra Mode) |
| Endless review cycles | Blocking/non-blocking triage plus a vote-based reviewer panel |
| Loop that only adds | Subtraction role, roadmap discipline |

## Key Takeaways
- **The agent has been fast enough for a while. The bottleneck is how you work.** Find where *you* are blocking the agent.
- Measure **sessions per developer**, and remove the human from each loop in turn.
- Replace "humans review code" with **"humans own the review process."**
- This keeps changing. What works now will change within a month.

## Related
- [[software-factory]]
- [[software-factory-openAi]]
- [[Harness-engineering]]
- [[managed-agents]]
- [[cut-the-noise-trusted-code-reviewer]]
- [[should-this-merge-merge-risk]]
- [[ureview-uber-code-review]]
- [[deepseek-super-agent]]
