---
tags: [AI, Agents, Multi-Agent, Orchestration, Code-Review, Verification, Research]
source: https://youtu.be/IA6tr2Vq-3s
channel: CS Dojo
speaker: YK Sugi (Senior DevRel Engineer, Google)
title: "7 agent orchestration patterns backed by research"
length: ~14 min
---

# 7 Agent Orchestration Patterns Backed by Research

## Overview
Many developers run agent teams **"by vibe"**: a team lead, managers, roles. **Is that actually effective?** And should you always use more agents for harder problems? **No.**

> [!important] The coordination tax
> "If one developer can build a project in one month, two developers can build it in two months." Extra agents add overhead. Too many middle managers hurts, and **sequential problems hurt the most**.

## The Five Building Blocks

### 1. Builder + Verifier
- One agent builds. A **separate agent with fresh context** verifies.
- The builder *can* check its own work, but a fresh verifier **performs better**, like human peer review.
- **In practice:** the main thread builds, then spawns a sub-agent to check its code and output.

### 2. Split Work into Lanes
- When work **splits cleanly** by area or folder (e.g. **front-end / back-end / docs**), parallel agents raise productivity.
- **Sequential work** (foundation → columns → roof) **backfires** with too many agents.
- **In practice:** the main thread splits the work into independent lanes, then merges the results.

### 3. Best-of-N
- The parallel version of "revert and try again": several agents explore different solutions at once.
- **Strongest when there are automatic checks** (tests, evals). Chess is the classic case, since engines can play each other. Without automatic checks it still helps, but less.
- **In practice:** the main thread spins up workers in separate **git worktrees**, runs deterministic tests or evals, and **keeps the winner**.

### 4. Council of Models
- Models **from different families** each propose designs, then **vote blind** (no one is told which model wrote which idea). Different families cover each other's **blind spots**.
- Then **synthesize** the strongest ideas or pick the winner.
- Best for **judgment-based work with no automatic check**: design, architecture, logos.
- *Example:* one model drew a ship-like logo he didn't like. Three models (including Opus and Fable) iterated over a few rounds, and the final version was much better.

### 5. Team of Reviewers
- Based on a **1995 study**: human reviewers **found more defects when each specialized in one area**. A newer study found the same for **AI judges**.
- Each reviewer focuses on one aspect, e.g. **UX, code simplicity, edge cases, security**. Choose the aspects for your project.
- **In practice:** the main thread spawns about four specialist reviewers, gathers their reports, and reviews them together.

### Choosing a Pattern (rough flowchart)
- **Simple task** → a single thread
- **Medium task** → builder + verifier
- **Separable work** → lanes
- **Auto-testable with many possible solutions** → best-of-N
- **Judgment or design** → council of models
- **High-stakes review** → team of reviewers

These are **guidelines, not rules**. Mix and match.

## 6. Manager Thread with Verbatim Passing
- **Motivation:** juggling many threads, he forgot which thread was doing what and even sent messages to the wrong one. So he had **one agent coordinate the others**.
- **The middle-manager problem:** a manager that **paraphrases** your request loses context and intent.
- **Fix:** the manager **passes your instructions verbatim** to workers ("YK said: '…'"), including attached voice messages, rather than restating them.

## 7. Combined Pipeline
```
Council of Models (design/architecture)
        ↓
Builder + Verifier (implementation)
        ↓
Team of Reviewers ──problems found──┐
        ↑                           │
        └──── iterate a couple of times
```
Each component is research-backed. The combination isn't directly studied, but in his experience it's solid for many problems.

## Demo: A Physics Engine from Scratch
- **100% C++ with zero dependencies.** It simulates light, rigid-body physics (motion, collisions), and **sound waves**. Games usually play **pre-recorded** sound, so simulating it is the novel part.
- **About 1 week, ~6 billion tokens, ~80,000 lines of code.** A human version would probably be somewhat smaller.
- He plans to open-source both the physics library and his orchestration setup.

## Key Takeaways
- **More agents ≠ better.** Pay the coordination tax only when work is **parallelizable** or **independently checkable**.
- **Fresh context verifies better** than self-checking.
- Use **best-of-N with automatic tests**, and a **council of diverse models** where only judgment can decide.
- **Specialized reviewers** catch more than generalists.
- Orchestrators should **quote, not paraphrase**, the human's instructions.

## Related
- [[agent-system-design]]
- [[Harness-engineering]]
- [[kiro-crew-team-of-one]]
- [[deepseek-super-agent]]
- [[ureview-uber-code-review]]
- [[formal-verification-coding-agents]]
