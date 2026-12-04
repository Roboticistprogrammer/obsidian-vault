---
tags: [AI, Coding-Agents, Spec-Driven-Development, EGM, Spec-Kit, OpenSpec, Superpowers, Design-Review]
source: https://www.youtube.com/watch?v=6loAUS0TXOc
channel: Prakash Pandey
speaker: Prakash Pandey
title: "Elephant-Goldfish vs Spec Kit, OpenSpec & Superpowers"
length: ~15 min
---

# EGM vs. Spec Kit, OpenSpec & Superpowers

## Overview
Four frameworks try to bring **engineering discipline to AI-assisted coding**:
- **GitHub's Spec Kit**
- **Fission AI's OpenSpec**
- **obra's Superpowers**
- **Google's Elephant-Goldfish Model (EGM)**, the newest of the four

Discipline matters most in **enterprise** codebases, which have existing apps, complex architecture, and years of business logic. Vibe coding alone isn't enough there.

All four follow the same loop: **research → plan → implement → verify**. They differ in how they structure those steps, which practices they enforce, and where they put the emphasis. The video compares them across **5 areas** to see where each puts its discipline, not to pick a winner.

## Elephant & Goldfish: The Core Idea
- **Elephant:** your main coding-agent session. It remembers the whole conversation and every decision.
- **Goldfish:** separate **subagents that start with a fresh context**. They get the concept plus reference material, but **not** the conversation history.
- **Why it matters:** after a long brainstorm, you and the agent share assumptions and may be attached to a solution. An agent that reviews its own work "already knows what you meant", so it misses gaps that were never written down. A goldfish reads the design **with fresh eyes**.
- The elephant brings goldfish findings back into the main session, and **you** decide what to accept, reject, or reconsider.

## Comparison at a Glance
| Area | EGM | Spec Kit | OpenSpec | Superpowers |
|---|---|---|---|---|
| **1. Understanding the codebase** | **Bootstrap**: hierarchical READMEs as an architecture map | Constitution plus feature spec, no documentation step (author uses RepoMix) | **Explore** examines code and docs | **Brainstorming** examines code and docs |
| **2. Shaping a feature idea** | Conversational interview, then **Goldfish critique** of the concept | **Specify** drafts a spec quickly, then **Clarify** asks questions | Optional conversational Explore | Conversational interview, one decision at a time |
| **3. Reviewing the tech design** | **Draft** interview, then a **5-stage Goldfish review** | Clarify / Checklist / Analyze | Artifact review plus validation | Conditional fresh-subagent **builder check** |
| **4. Implementation** | Not prescribed (bring your own) | `tasks.md`, ordered by dependencies | `tasks.md`, more flexible | **TDD**, a subagent per task plus 2 reviews, progress ledger |
| **5. Docs vs. code over time** | **Doc drift report** | **Converge** (implementation vs. spec) | **Verify** plus **Archive**, living specs | Testing, review, verification during the build |

## 1. Building Context About an Existing Codebase
- **EGM Bootstrap** generates a README for each directory:
  - **Leaf directories:** describe the code, components, and behavior.
  - **Higher directories:** summarize what's underneath and how the parts fit together.
  - Together they form a reusable **architectural map**, so the agent doesn't rediscover the app every time.
- **Gotcha:** in the author's Codex setup, the agent didn't consult those READMEs on later tasks by itself. He added an instruction to `AGENTS.md` telling it to read the relevant READMEs as it moves through the codebase.
- **Spec Kit:** has no equivalent step. Its *constitution* defines project principles, and spec and plan focus on the feature. The author packs the repo into one AI-friendly file with **RepoMix**. Serena is another option.
- **OpenSpec Explore / Superpowers Brainstorming:** tell the agent to examine code and docs first, and can also use a RepoMix file.
- **Trade-off:** Bootstrap (reusable docs) and RepoMix (packed context) both cost work and tokens. He hasn't compared them on the same repo. All four frameworks *can* understand existing code. EGM is the only one with an **explicit workflow for a hierarchical map**.

## 2. Turning a Rough Idea Into Something Concrete
- **EGM and Superpowers feel similar:** a progressive interview inside the agent session, one decision at a time. This can run long, which the author sees as a **positive**:
  - It makes you think through things you'd otherwise miss.
  - You don't need every answer. You can ask the agent to explain more simply or to recommend an option.
  - EGM didn't always offer a recommended answer, so he sometimes had to ask for one.
  - Similar to Matt Pocock's **grill-me** skill: it can get annoying, which is the point.
- **OpenSpec Explore:** a similar conversational experience, but looser, without a fixed interview structure.
- **Spec Kit:** *Specify* makes reasonable assumptions and writes a spec fast, then *Clarify* asks targeted questions. The author found himself **reading long Markdown specs** to review decisions that were already made. He prefers growing the idea through conversation, but some developers prefer a quick structured spec to review. Spec Kit also has an optional *idea assessment* workflow plus a Copilot questioning preset, which he hasn't tried.
- **EGM's distinguishing feature:** after the elephant shapes the idea, **independent goldfish reviewers critique the concept** *before* detailed design. They look at it from several angles: **necessity, cost, compatibility, developer experience, maintainability**.
- **Superpowers has something close:** for larger written designs, a fresh subagent runs a **builder check**. That is a narrower test of whether an implementer could build from the design, not a critique of the concept from several angles.

## 3. Stress-Testing the Technical Design
- **EGM Draft:** another interview. The elephant works through technical decisions with you and writes a design doc covering architecture, approach, trade-offs, and implementation details.
- **EGM Review:** goldfish subagents with fresh context run **5 stages**:
  1. **Zoom out:** Are we solving the right problem? Is there a simpler approach?
  2. **Comprehension:** Can someone understand the design *without* the original conversation?
  3. **Technical critique:** What could break? Missing edge cases, architectural conflicts, operational risks?
  4. **Zoom out again:** Did the fixes add unnecessary complexity?
  5. **Implementation readiness:** Is it detailed enough for a coding agent to build without critical assumptions?
- **Consolidated review mode:** merges all findings into one Markdown report, sorted into **blockers / major / minor**.
  - Work through them with the elephant one by one or in a batch: **accept, contest, or decline**.
  - The elephant revises the design, and you re-run the review to see what's left.

> [!tip] The goal isn't to satisfy every goldfish
> The point is to challenge the design, fix what matters, and make informed decisions before implementation.

- **Spec Kit:** *Clarify* (ambiguous requirements), *Checklist* (spec quality), *Analyze* (consistency across spec, plan, and tasks).
- **OpenSpec:** artifact review and refinement plus validation checks.
- Neither one prescribes **fresh-context subagents running a multi-stage design review**.
- **Superpowers** comes closest, but its builder check is conditional and isn't a 5-stage process.

## 4. After Design Approval: Coding, Testing, Tracking
Big changes span several sessions, so the agent needs to know what's done, what's pending, and where to resume.
- **Spec Kit and OpenSpec:** both generate a **`tasks.md`**. The implement commands tick tasks off, which gives a persistent record across sessions. Spec Kit organizes tasks more explicitly by dependencies and requirements. OpenSpec is looser.
- **Superpowers:** the most opinionated.
  - It breaks the design into small, testable tasks with **TDD**: write a failing test, then just enough code to pass it, then refactor while the tests stay green.
  - In **subagent-driven implementation**, a fresh subagent builds each task, followed by **two independent reviews**:
    - Spec compliance: did we build what was asked?
    - Code quality.
  - A more direct path without per-task subagents is also available.
  - Plan-driven implementation keeps a **progress ledger** of completed work, test results, and decisions. This lets the agent resume after a session ends or its context gets compacted.
- **EGM:** the design includes a detailed implementation plan with proposed code changes and verification expectations. It **does not prescribe how to execute** it: no TDD and no built-in task tracking. For multi-session work, you arrange progress tracking yourself.
- **Idea to try:** use the **EGM-reviewed design with Superpowers' implementation workflow**. The author hasn't tested this yet.

## 5. Keeping Design Docs Aligned With Code
- **Spec Kit:** *Converge* checks the implementation against the spec and plan.
- **OpenSpec:** *Verify* checks a finished change. *Archive* keeps project specs up to date (living specs).
- **Superpowers:** testing, review, and verification throughout the build.
- These all answer *"did we build what we planned?"* The harder question is **six months later**: after enhancements, refactors, and fixes, does the design doc still describe the app?
- **EGM's doc drift report** compares existing design docs to the current code and flags differences.
  - *Example:* the doc says an API stores idempotency keys **in the database**, but someone later switched to an **in-memory store** without updating the doc.
  - It **doesn't decide** whether the code or the doc is right, and it **doesn't monitor continuously**. You run it when needed.
- Others could build something similar with custom instructions (OpenSpec's living specs especially). EGM's value is a **dedicated, repeatable workflow**.
- **Why it matters for agents:** agents rely on existing docs to understand the system. **Stale docs lead the next agent to wrong decisions.**

## Takeaways
- Each framework puts discipline in a **different part** of the lifecycle:

| Framework | Where its discipline goes |
|---|---|
| EGM | Independent design review and doc drift |
| Superpowers | TDD and subagent implementation |
| Spec Kit | Structured specs and tasks |
| OpenSpec | Flexible, living specs |

- The author likes the **conversational, one-decision-at-a-time** style (Superpowers / OpenSpec), partly because he learns new concepts along the way. He wants to combine it with **EGM goldfish reviews** plus a structured implementation flow.
- **EGM's full workflow is overkill for small, low-risk changes.** Use your normal workflow for those.
- You don't have to commit to one framework or run every step on every change. **Match the level of rigor to the problem:**
  - understand the code
  - challenge assumptions
  - make sound design decisions
  - verify independently

## Related
- [[Spec-Driven Dev]]
- [[cut-the-noise-trusted-code-reviewer]]
- [[fighting-code-slop]]
- [[ai_coding_agents_20_agent_workflow_summary]]
