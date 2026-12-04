---
tags: [AI, Code-Review, Merge-Risk, Auto-Approval, Qodo, Software-Factory, Automation]
source: https://www.youtube.com/watch?v=u97zh6Rx8to
channel: AI Engineer
speaker: Itamar Friedman (Qodo)
title: "Should This Merge?"
length: ~13 min
---

# Should This Merge? Merge Risk as the Key Signal

## Overview
AI code generation lets us split a task into many subtasks and work on them in parallel. The result is a **pile of PRs**, and review times keep getting longer. Most AI code review tools (Qodo included) report **findings**: what's wrong in the code. Humans still have to review those findings, so the bottleneck remains.

**Itamar's thesis:** the killer feature for AI review is answering *"Should this PR merge?"* That requires estimating **merge risk**, so AI review knows when to **block**, when to **auto-approve**, and when to **call a human** for high-level judgment or specialist input.

## Why PRs (and Work Packages) Still Matter
- PRs no longer arrive one at a time. **Nine might land across four repos**, all needing approval together.
- The PR is still a useful unit: you can **revert, recover, and blame** a small change.
- So automate approval of **both the PR and the whole work package**.

## Findings ≠ Risk
Findings answer *"what's wrong?"* Automation also needs *"what can go wrong?"*
- Can I revert or undo this?
- What are the possible failure modes? Is it recoverable?
- How bad is it if it goes wrong?

A single label like "merge risk: medium" doesn't give you anything to act on. **Break it down.**

## The Three Orthogonal Dimensions
| Dimension | Question | Example |
|---|---|---|
| **Potential damage** | How bad if it breaks? Includes business criticality and whether it's a **one-way door** (can't be undone) | A shared transaction library is worse than docs. **Database migrations** are hard to reverse. |
| **Blast radius** | How far does it *reach*? Which user stories and components does it affect, even indirectly? | A change to a widely imported module |
| **Behavioral complexity** | How hard is it to reason about? Hard for humans **and** AI. | Algorithm, concurrency, or ordering changes |

- **Size ≠ complexity.** They correlate, but a small concurrency change can be very complex.
- The three are **orthogonal**, so each adds information. Keep *reach* in blast radius and *criticality* in potential damage.

## Reporting Merge Risk
- Triage labels are useful but **not enough**.
- Write a **senior-reviewer-level description**: concise, not too much and not too little. Example:
  > **Merge risk: Medium**, because blast radius is High, complexity is Medium, and potential damage is Medium.
  > One sentence for each dimension, plus a short summary or what to do next.
- Link to a **full report** and supporting code or checks as justification.
- Include a **prompt for an agent** to change the PR so the risk drops (medium → low). This is a major use case.

## Make Risk Estimation a Separate, Re-runnable Step
- It's **not a one-time verdict** at the end of review. The point is to **mitigate risk, then re-estimate**.
- Keep it **independent of the findings review** (it can share a commit with the findings review, but treat it as a separate step).
- This changes developer mindset: **same (or similar) spec, lower risk** is exactly what enables automation.

## The Three-Lane Policy
```
             ┌──────────────────────────────────────────────┐
  LOW   ───▶ │ 🟢 Auto-approve (even 30% of PRs is a big     │
             │    throughput win)                            │
             ├──────────────────────────────────────────────┤
  MEDIUM ──▶ │ 🟡 Human reviewer on the PR or work package   │
             ├──────────────────────────────────────────────┤
  HIGH  ───▶ │ 🔴 Human reviewer on PR + work package, and   │
             │    also review the spec / plans               │
             └──────────────────────────────────────────────┘
```
- You choose the exact policies. The goal is to push as many PRs as possible into **green**, fewer into yellow, and as few as possible into red. Red won't reach zero soon.
- This setup is what moves you toward **software factory Level 4 (L4)** automation.

## Summary Principles
1. **Orthogonal metrics beat one number.** They're actionable and explainable.
2. **Explanations, not just labels.**
3. **Never allow "unknown".** Unknown = high risk. Improve your software factory's signals for higher accuracy.
4. **Score the work package too, not just the PR.** PRs that ship without the rest of their package are waste, and drift is hard to fight even with AI.
5. **Merge risk is a composable, independent signal** you can re-run many times.

> [!quote] The goal
> At L4 automation, humans don't make every small judgment call like reviewing every PR. **The system knows when to call a human.**

## Appendix Q&A
- **Why not let the coding agent score its own merge risk?** In the same session, LLMs tend to **agree with the work already done**, and the harness adds its own bias. Use an **independent** reviewer.
- **Labels:** show the **individual dimension labels** (damage / radius / complexity), not just overall risk. They enable different kinds of automation.
- **Merge risk isn't the only gate.** Two PRs with the same overall risk can get different auto-approval decisions because of *other* signals:
  - Were all the other findings **addressed**? Addressed doesn't mean accepted.
  - Security findings, other AI review findings, and so on.
- **Potential damage** is arguably the most important of the three dimensions.
- Qodo's UI shows overall risk plus a short explanation of each dimension. Each one expands to the one-sentence explanation and more detail, for humans or agents.

## Related
- [[ureview-uber-code-review]]
- [[cut-the-noise-trusted-code-reviewer]]
- [[software-factory]]
- [[software-factory-openAi]]
- [[egm-vs-speckit-openspec-superpowers]]
