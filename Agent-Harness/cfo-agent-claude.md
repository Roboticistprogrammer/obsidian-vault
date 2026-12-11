---
tags: [AI, Agents, Claude, Finance, FP&A, Variance-Analysis, Scheduled-Tasks, Skills, Domain-Agent]
source: https://youtu.be/2_0PCBuuaI8
channel: Nicolas Boucher
speaker: Nicolas Boucher
title: "Build a CFO Agent in Claude (it saves 10 hours/week)"
length: ~14 min
---

# Build a CFO Agent in Claude

## Overview
Nicolas Boucher has trained 50,000+ finance professionals in AI. He built a **finance monitoring agent** in Claude that, every month on its own:
1. Opens the month-end files.
2. Works out **why profit missed target**, with proof.
3. Emails the CFO a short note plus a **3-page PDF**, including **the decisions needed and who owns each**.

No uploads and no prompting. A variance review that took the team **2–3 days** after each close is now **~10 minutes of decision-making**.

### Chat vs scheduled task vs agent
| | What it is |
|---|---|
| **Chat** | You do everything: upload, prompt, decide the next step |
| **Scheduled task** | The same fixed steps every time, no adaptation |
| **Agent** | A clear job, context, tools, and rules. It **adapts to what the numbers show** while following your rules (materiality, required evidence, when a human must step in) |

> [!quote] Mental model
> Treat it like a **new analyst joining the team**: give them company files, tools, methods, a job description, and rules, then let them work.

## Step 1: Define the Job
- Example company: **AquaPure**, a beverage maker with a bottling plant in Dallas.
- **Job:** review the latest closed month, decide what deserves attention, investigate it, and send a **finance exception report**.
- **Keep the job broad on purpose.** Don't say "check gross margin". If you knew where the problem was, you wouldn't need an agent. **The data decides what gets investigated.**
- **Fixed output:** a short email to the CFO with a 3-page PDF covering what happened, why it matters, the **$ impact**, and the **decision a human must make**.

## Step 2: Provide the Data
> "An agent can only investigate what it can reach."

One Google Drive folder (**AquaPure Finance**) holds the **monthly pack of 4 files**:
1. **P&L**: actual vs budget vs last month
2. **Sales**: by product and by customer
3. **Costs & KPIs**: COGS (cost of goods sold), opex, operational metrics (volume, electricity use)
4. **GL postings**: every journal entry behind the P&L

**Robust to file naming:** the agent doesn't depend on names like "P&L final v2". It reads what's in the folder and **detects the month from inside the files**. Turn on the **Google Drive connector** in Claude.

## Step 3: Build the Agent (in a Claude Project)
A **Project** keeps the context and instructions available on every run, so the agent doesn't relearn the company monthly.

### Onboarding pack (knowledge files)
1. **Company file**: what AquaPure does, its numbers, what's in the monthly pack, definitions, owners, and **6 reconciliation checks** proving the files agree with each other.
2. **What counts as important**: *spend the most time here; it's where you "download your brain"*. Materiality thresholds, **red flags** (manual journals, invoices dated in the wrong month, pending approvals, the same supplier with the same amount twice), and how deep to dig. Without it you get a flat variance report where every line looks equally important: **AI slop**.
3. **Report and email format**: what the report must show, recipients, how it's sent. Favorite rule: **as few words as possible**.
4. **Branding script**: renders the PDF in company style **and checks that the numbers add up** before anything goes out. Claude wrote it.

### Skills (how to work)
**Skill 1: Monthly Variance Investigation**, which works like a senior FP&A (financial planning & analysis) analyst in 6 stages:
1. **Validate the data** before any analysis.
2. **Map the month** line by line vs budget and vs last month.
3. **Decide what deserves investigation.**
4. **Decompose each variance into drivers**: volume vs price, usage vs rate.
5. **Trace to journal entries** and **test at least two alternative explanations**.
6. **Build the EBITDA bridge and recompute every number** before writing a word.

**Skill 2: Branding**, so output looks like it came from the finance team.

### `agent.md`: the job description
> **Files = onboarding pack · Skill = training · agent.md = job description**

- **Role:** "You are the finance monitoring agent for AquaPure Beverage. Work like a careful FP&A analyst: thorough, skeptical, and clear about what you know and what you don't."
- **Resources:** 3 files, 2 skills, 2 connectors (**Google Drive** to read, **Gmail** to send).
- **Behavior rules:**
  - **Evidence first.** Every number has a source.
  - **Keep facts and interpretations apart.** Guesses are labeled "likely".
  - **Stop when the evidence stops.**
  - Anything it can't prove goes to **a human, with an owner and a precise question**.
- **Hard limits:**
  - **Exactly one email per run**, only to recipients listed in file 3.
  - It **only reads** files written by others.

He offers the `agent.md` and all project files free (linked in the video description).

## Step 4: Automate It
Two options:
- **Schedule tab** → new scheduled task ("AquaPure Monthly Finance Monitoring") with the instruction: *"Run the workflow exactly as described in agent.md, from reading the data to sending the email with the PDF attached."*
- **From inside the project:** prompt "create a scheduled task for this."

**Cadence:** the **5th of each month at 9:00 AM**, after close. If the new pack isn't there yet, it **still runs and warns at the top of the report**. Next month, just drop the new files in the folder.

## Demo Run
1. Loads the 3 project files and both skills.
2. Finds the 4 Drive files and **confirms they're all for the same month**.
3. Runs the **6 data checks**.
4. Scans every P&L line and the journal entries for red flags.
5. Builds the PDF, **opens every page to check how it looks**, and verifies the attachment isn't broken.
6. Sends the email.

**The email:** month-specific subject, short body, "**3 decisions needed**". EBITDA is below budget, mainly from an **unapproved Costco promotion extension** and a **higher electricity tariff**.

> [!tip] Put the headline in the email
> Don't make readers open the attachment to learn the big news. Put the key insight and the needed decision **in the email body**. Good practice even without AI.

**The PDF:**
- **Page 1: month on a page.** Headline, 4 KPI cards (revenue on plan; gross profit and EBITDA below), and **decisions needed, each with an amount and an owner**.
- **Page 2: what went wrong.**
  1. **Costco promotion**: the agreed first-half discount was **extended into the second half at a deeper rate** to match a competitor, plus a paid extra in-store display. **The approver hasn't signed it.** The agent fairly credits the extra volume, but it's nowhere near enough to pay for the discount. Question goes to the **commercial director**.
  2. **Electricity**: the fixed-price contract **ended in August**, so September was on market rates. **Usage was flat; the rate rose.** It will recur monthly until a new contract is signed. (His aside: long fixed contracts are worth it under uncertainty, as COVID and the Ukraine war showed.)
  3. **Small flag**: an **August invoice booked in September**, a timing difference that flattered August. Question goes to the **controller**.
- **Page 3: the detail.** P&L bridge line by line (sold more than planned, but discount and power ate it), the operational view (more volume, mostly Costco; more discount; higher cost per unit of power), and **proof that all reconciliation checks pass**.

## What You Need (Recap)
- 1 Google Drive folder with 4 monthly files
- 1 Claude Project with 5 context files (company, materiality, report format, branding script, plus skills)
- 2 skills: variance investigation, branding
- 1 `agent.md` job description
- 2 connectors: Google Drive, Gmail
- 1 scheduled task

## Rolling It Out Safely
- **Start with drafts.** Have the agent show you the email before sending, like a new hire whose emails you review for the first 2–3 months.
- Once it's reliable (~99%), let it **send with you in CC**, and keep reviewing.
- If a mistake slips through, own it and correct it, as you would with a human. **You save the time and keep your credibility.**

## Key Takeaways
- **Broad job, strict rules.** Let the data choose what to investigate, but codify materiality, evidence, and escalation.
- **Context design = files (knowledge) + skills (method) + agent.md (role, behavior, limits).**
- The **materiality/red-flag file** is where expertise lives, and it's what prevents slop.
- **Evidence first, facts ≠ interpretation, stop when evidence stops, escalate with owner + question.**
- **Hard guardrails on side effects** (one email, fixed recipients).
- **Lead with the decision**, not the report.

## Related
- [[domain-specific-agents]]
- [[managed-agents]]
- [[agent-system-design]]
- [[agent-orchestration-patterns]]
