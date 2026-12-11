---
tags: [Coding, Testing, Formal-Verification, Property-Testing, fast-check, TLA+, Bend, Lean, Agents, Software-Factory]
source: https://www.youtube.com/watch?v=V549brOY5ow
channel: Warp
speaker: Warp team (webinar)
title: "Formal verification for coding agents: a complete guide"
length: ~56 min
---

# Formal Verification for Coding Agents

## Overview
Agents are patient and will work as long as you let them. So can we **find bugs before users report them**, instead of waiting for "Windows is slow" or "Linux install breaks on Arch"? Formal verification tools used to be too time-consuming for anything but the most mission-critical systems. **Agents make them accessible to everyday apps.**

> [!quote] The shift
> Formal verification means moving from **testing cases one at a time** to **describing rules that must always hold**, and letting a tool hunt for violations.

## The "Flipping Stones" Model
- Picture every bug your app *could* have, ordered by severity. Engineering means **flipping over as many stones as possible before shipping**.
- Unit tests, E2E tests, and agent computer-use checks each flip stones **case by case**. The space is effectively infinite, so you stop at a time/token budget and **users find the rest** in production.
- **Combinatorial explosion:** each feature added multiplies the interactions to test (lists × nesting × bold × headings…). Thousands of cases.

## Level 0: Static Types (the simplest formal verification)
- Declaring `balance: int64` (positive) **proves a rule holds for all cases** with no tests. A dynamic language needs tests asserting the balance never becomes a string.
- **First advice:** have agents build in **statically typed** languages. The interesting part is bringing the same idea into **business logic**.

## Level 1: Property Testing with **fast-check** (TypeScript)
**Property** = an invariant that holds for any input. Example: a Markdown ↔ rich-text editor must survive the **round trip**: `encode(decode(doc)) == doc`. Open, close, and reopen should give the same document.

**How it works:**
- You define generators (character sets including Unicode, emoji, special characters; min/max lengths; formatters) and a sample count (e.g. **5,000**; it can go to 10–15K).
- fast-check generates inputs to **break the rule**. It isn't pure brute force: on a failure it **shrinks/drills down** to similar failing samples, so you get **classes of bugs**. It's smarter than Faker-style random data.

**What it found on the first run (9 failures):**
- A document containing just `#` (meant as plain text) came back as a **heading**. Nobody thought of this, agent included.
- Literal punctuation at the start of a line was misread as syntax.
- **Overlapping runs** (bold + italic + strikethrough) broke serialization, which is exactly the combinatorial problem.
- URL and link edge cases.
- A test suite of ~100 hand-written documents shrank to a short property file plus a few specific cases.

**Workflow:**
1. Run the property test, then have AI summarize the report.
2. Turn notable failures into **regular unit tests** (e.g. the `#` case).
3. Fix, then **re-run**, because it samples up to a bound and may find more.
4. **Keep fast-check committed** as a "test uncoverer". It's deterministic enough for CI; just watch the runtime with large samples or dictionaries.

**Where it shines:** serializers, core logic, **migrations** (fire thousands of requests at old vs new systems). Anthropic reportedly uses fast-check for Claude Code (via Addy Osmani).

**Other languages:** Go has built-in fuzzing. Look for "property testing" or "fuzz" libraries. Generators can produce structured data and **sequences of actions** (e.g. arrays of create/update/delete).

## Level 2: Model Checking with **TLA+**
- **For sequences and race conditions** in critical infrastructure. AWS famously used it for **S3**.
- **The limit of sampling:** fast-check can test sequences, but what if the 5,001st sequence is the one that breaks? You end up tuning sample counts against CI time.
- **TLA+ explores the full state graph** (BFS-like). It computes the exact number of reachable sequences (e.g. 13,215) and checks **all** of them. It's bounded and exhaustive.

**Example: a file sync service** (local-first, like Linear or Warp Drive). Clients create, update, and delete concurrently: same-name creates, update-vs-delete races.
- Rule: **"Push does not overwrite unseen edit."** Conflicts should produce a **conflict file** (like iCloud or Dropbox) instead of overwriting.
- TLA+ found the rule held only on **push**. On **pull**, the server version **silently overwrote local edits**: a gap in the author's own thinking.

**Trade-offs:**
- It's its own language (`.tla`), and the checker runs on **Java**.
- **You model the app, not run it.** That creates a **translation gap and drift risk** between the model and real code; agents could keep them in sync in CI.
- Use it where actions are **discrete** (CRUD, protocols), not for things like "every possible document".
- Alternatives: **Quint** (modern syntax), **everystate** (faster, no Java; a viewer tip).
- Even if TLA+ looks foreign, an afternoon is worth it if it surfaces real bugs. This is where you **trust agent summaries more**.

## Level 3: Proofs with **Bend + Lean** ("final boss", experimental)
- The goal: **prove** code correct from how it's written, beyond type checking. No sampling, and in theory no test suite.
- **Bend** is a new language that compiles to other languages (e.g. JS) and is checked through **Lean**, the proof language that originated at Microsoft. Three files:
  - **Implementation**: compiled to JS and imported into the app, with **no drift**. Integer types need some bridging.
  - **Laws**: e.g. for *all* file paths (nested folders, Unicode, spaces) and image sources, moving a Markdown file **also moves its `.assets` folder**, so relative image links always resolve.
  - **Proof**: a mathematical proof that the implementation satisfies the laws.
- **The result:** it caught a bug class tests had missed (spaces and special characters when moving into nested folders). The compiler **rejected the implementation until it satisfied the proof**, so the agent iterated against the proof.
- **Costs:** a slow compiler, a new language for the team, and code review that is still human-paced. Use it only for critical infrastructure for now. It's a **direction the industry is exploring**.

## When to Use What
| Tool | Use for | Skip when |
|---|---|---|
| **Static types** | Everywhere | — |
| **E2E smoke tests** | Most app surface area, user flows | — |
| **fast-check / property tests** | A rule that must always hold **and** exhaustive unit tests would need 200+ cases (serializers, core logic, migrations, file moves) | Low-traffic features (though agents make even these cheap) |
| **TLA+ / model checking** | Mission-critical **sequences**: sync services, distributed infra, race conditions | Non-discrete input spaces, or when fuzzing is enough |
| **Bend + Lean proofs** | Experimental; critical infra where you want proofs | Most code today |

> fast-check alone covers a lot. Add TLA+ and "99% of your test coverage is in great shape."

## Q&A Highlights
- **"Do I need this if I tell my agent to make no mistakes?"** Yes. Models aren't rigorous enough to enumerate every case, and **running fast-check is far cheaper** than agents burning tokens thinking through cases.
- **Property vs unit tests:** a property describes a rule for *any* case. Unit tests check isolated cases. Properties catch the gaps.
- **Is TDD dead?** "More alive than ever." Property tests surface failing cases, which become tests, and agents write code to satisfy them.
- **Skills:** add property testing to your **test-pyramid / writing-tests skill** so agents know to reach for it on core logic. You can also require property tests in the pipeline before a PR.

## Key Takeaways
- Move verification from **enumerating cases** to **declaring invariants**.
- **Escalation ladder:** types → property tests (fast-check) → model checking (TLA+) → proofs (Bend/Lean). Use only as much rigor as the system's criticality warrants.
- Agents make these once-niche tools cheap. Bake them into **software-factory pipelines** so agents verify their own work before review.
- More: Warp Learn's "Software Factories" course (warp.dev/learn).

## Related
- [[software-factory]]
- [[software-factory-openAi]]
- [[fighting-code-slop]]
- [[cut-the-noise-trusted-code-reviewer]]
- [[should-this-merge-merge-risk]]
- [[kiro-crew-team-of-one]]
