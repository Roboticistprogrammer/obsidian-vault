---
tags: [AI, Code-Review, Multi-Agent, Uber, Observability, Evals, Agentic-SDLC, Platform-Engineering]
source: https://www.youtube.com/watch?v=EL123UNokkI
channel: AI Engineer
speaker: Will Bond & Ameya Ketkar (Uber)
title: "Building uReview, Uber's Multi-Agent Code Review Engine"
length: ~16 min
---

# uReview: Uber's Multi-Agent Code Review Engine

## Overview
Uber built **uReview**, an in-house automated code review platform, because **code review became the bottleneck**. PR volume and size have grown over the past 24 months, and the median **time to first review went from ~3 h (2024) to ~9 h (2026)**.

**Scale:** thousands of engineers, hundreds of teams, 12 sites, and **6 language-specific monorepos**.

The talk covers three focus areas:
1. Improving quality and cost through **observability and evals**.
2. **Team customizations** at scale.
3. Reviewing for the **inner loop (agents) vs. the outer loop (humans)**.

## Why Build In-House?
| Constraint | Why off-the-shelf tools didn't fit |
|---|---|
| **Phabricator** | Uber is still migrating from Phabricator to GitHub, and most vendors don't support Phabricator |
| **Inner-loop consistency** | Coding agents must get the *same* review, with the same rules, as humans (part of the agentic SDLC) |
| **Distributed ownership** | Hundreds of teams can't be managed centrally. Rules and knowledge must plug into the **existing team ownership system** |
| **Risk-aware routing** | Not all code gets the same review. Risk profile and complexity decide how a review runs |
| **Guaranteed coverage** | Security and compliance reviews must run on *everything*, not depend on teams remembering to run a skill |

## Architecture
```
 Surfaces:   GitHub      Phabricator      Agent loop (inner loop)
                 \            |            /
                  ▼           ▼           ▼
             ┌──────────── uReview service ────────────┐
             │  takes review requests, gathers user     │
             │  feedback, routes requests               │
             └───────────────────┬──────────────────────┘
                                 ▼
   Generators (tuned for different performance/cost trade-offs)
   + adapters to third-party reviewers (to benchmark against)
                                 ▼
   Post-processing: rate → categorize → filter → deduplicate
                                 ▼
   Only high-confidence, actionable comments reach engineers

   Feedback + evaluation loop runs along the bottom
```

## Focus 1: Observability & Evaluation
- **Humble start:** a single "check logic per file" prompt, a simple agent for thorough reviews, and a dispatcher to choose the generator. Observability was shallow (cost, an NPS survey, Google Forms, Slack support). The **quality-to-cost ratio was all over the place**.
- **Step 1, sentiment:** they classified developer replies to uReview comments (positive/negative, plus categories). This surfaced whole classes of fixable issues and moved many PRs into the high-quality, low-cost quadrant.
- **Step 2, deeper signals:**
  - **Address rate:** does the developer actually act on the comment?
  - **Runtime profiling of agent trajectories:** which tools it called and how it reasoned. This let them tune runtime so the agent reaches high-quality results **fast and cheap**.

> [!important] Key learnings
> - **The model doesn't know when it's wrong.** It always sounds 100% confident. It needs **team guidance** (style guides, patterns, anti-patterns) built in.
> - **Guardrails on turns:** tell the agent what *not* to spend turns on. Review has a time budget, and wandering leads to worse reviews.

## Focus 2: Team Customizations
**Review stack, from generic to team-specific:**

| Layer | What it does |
|---|---|
| **Single-file reviewer** | General "find all logic bugs in this file" |
| **Multi-file deep reviewer** | Applies each monorepo's style guides and anti-patterns across files |
| **AI linters** | Few-shot rules with deterministically gathered context, for systematic and mechanical issues |
| **Custom agents** | Defined by each team: linked to a knowledge base and past PRs, with their own review skill |

**What made it work at scale:**
- **Piggyback on Uber's ownership model** to roll out to teams logically.
- **Put customizations next to the code** so teams can keep updating them quickly.
- **Smart deterministic routing:** which team gets which review, model, and generators.
- **Show the observability to teams** (trajectories, address rate, sentiment), so a team can see "devs don't like this rule of mine" and fix it. Also share it with everyone contributing to the platform.

> [!tip] Writing a skill is easy; running it at scale is hard
> Teams wrote review skills quickly by asking Claude to go over their past PR reviews and write one. The hard part was running those skills **at scale with consistent quality and low cost**. That took many iterations from both the platform team and each rule-writing team.

## Results
- **~25,000 comments/week**
- **~10%** get some feedback, and only **~4% of PRs** get negative feedback.
- **~67% overall address rate**, and **~¾ of high-severity issues** get addressed.
- Compared with a naive implementation: **cost down ~60%**, **quality/accuracy up ~70%**.

## Focus 3: Inner Loop vs. Outer Loop
With the agentic SDLC, engineers touch code less and often don't write it. Humans still approve, but Uber expects a share of code to soon **land with automatic approval**. One review platform serving both audiences means tuning for each:
- **Interface:** an obvious difference between agents and humans.
- **Accuracy must be *higher* for agents.** Low-quality comments make an agent fix something, get re-reviewed, then undo the fix, going back and forth.
- **Nits:** agents will happily fix 100 nits that would frustrate a human.
- **Feedback is the big problem:** most of uReview's quality came from **human feedback**. With fewer humans in the loop, that signal shrinks, which risks quality decline and slop.

**"Expanding" the outer loop instead of killing it:**
- Humans aren't removed from review. Their responsibilities **move up a layer**.
- Agents handle implementation details (performance tuning, API compatibility).
- Human reviewers focus on **architecture, domain expertise, and product thinking**.

## Takeaways
- Treat code review as a **platform**: one service, many surfaces (including agents), pluggable generators, and post-processing that removes noise.
- **Measure behavior, not opinions:** address rate and agent trajectories beat surveys.
- **Spread rule ownership to teams**, but centralize routing, cost control, and mandatory checks (security and compliance).
- Plan for the inner loop now: **agent-facing review needs higher precision**, and you need new feedback sources as human feedback fades.

## Related
- [[cut-the-noise-trusted-code-reviewer]]
- [[should-this-merge-merge-risk]]
- [[fighting-code-slop]]
- [[software-factory]]
- [[Harness-engineering]]
