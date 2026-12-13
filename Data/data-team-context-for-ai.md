---
tags: [Data, Data-Engineering, Agents, Context, dbt, Fivetran, Data-Warehouse, MCP, Vector-Search, Analytics]
source: https://youtu.be/jluFLznjXSo
channel: AI Engineer
speaker: George Fraser (CEO, Fivetran)
title: "The New Job of the Data Team Is Providing Context to AI"
length: ~27 min
---

# The New Job of the Data Team: Providing Context to AI

## Overview
George Fraser is CEO of **Fivetran**, which has merged with **dbt Labs**, so the company now both moves and transforms data. His thesis: **"BI is dead."** Agents write SQL and build charts, so dashboards become short-lived **"artifacts"**. The data team's new job is **connecting AI to context**, so open-ended questions ("give me your three best ideas for improving pipeline conversion") get **correct, data-grounded answers**, for humans and for autonomous agents alike.

## The Emerging Pattern (last ~6 months)
Tech-forward companies all built in-house **data agents on top of their existing BI data stack**:

| Company | Agent | Stack notes |
|---|---|---|
| **Ramp** | Agentic data analyst (since last year) | dbt + Snowflake |
| **Stripe** | "Kai" (knowledge AI) | Stripe's data platform |
| **DoorDash** | "Vera" | Fivetran + dbt, modeled data |
| **OpenAI, Anthropic** | In-house data agents | Long-time Fivetran customers. Both have blogged about it |

> [!important] The key insight
> **AI is a new consumer of the same data stack.** Business systems → replicate to warehouse/lake → **model** → serve BI *and now agents*. AIs are anthropomorphic: **what makes data work for people makes it work for AIs**.
> - Centralize in one database (so you can **join across systems**).
> - **Model it to your business.** Modeling is simplification over messy source data.
> - Every past investment in organizing data for humans **carries over to agents**.

**What's new:** **unstructured data** becomes usable. Agents can speed-read 1,000 call transcripts that match some criteria.

## Anti-Pattern: the "MCP Web"
Wiring the assistant via MCP to every system of record (Salesforce, Jira, Slack…) **sounds right but fails in practice**:
- It's like asking an analyst to answer business questions by **clicking around every SaaS app**: slow and error-prone.
- **Source data is messy** ("if you don't have a messy Salesforce, get out of here"). The warehouse is where it's cleaned to business rules.
- **The query languages are terrible:** SOQL, JQL, Slack search terms.
- **No joins across sources.**
- **MCP tools still have a role:** **taking actions** and fetching **individual fresh records** (federated, no replication lag). Just not for gathering business context.
- MCP itself isn't the problem. Fivetran's agents connect via an MCP server too. **The problem is pointing at the source-system tools.**

## How Fivetran Does It Internally
```
Clients: Slack data bot · Claude · autonomous support agent
        ↓ (MCP server)
BigQuery warehouse ← ~10-year-old dbt model (same one serving BI/Looker)
        + agents schema (map of the DB) + vector indexes (unstructured)
```
- The **autonomous support agent** answers customer questions **when it's highly confident**, using the same BI stack.

### Give the agent a map, not "go look around"
- Connecting an agent to a raw DB and saying "explore" gives poor answers. It's better than 6 months ago, but still not good enough.
- **You don't need a context-catalog vendor.** "Metadata is a kind of data. Put it in your database."

> [!tip] The `agents` schema convention ("agents.md for databases")
> - Create a schema named **`agents`**.
> - Add a table **`agents.root`**: a column of **Markdown blobs** describing the other tables in the `agents` schema.
> - The other tables are up to you. Fivetran production loads **Looker model metadata** there. The demo uses three: **tables, columns, joins** (descriptions plus how to join).
> - The agent's **system prompt is tiny**: "Go read `agents.root`." When the DB evolves, the agent picks it up automatically.

### Why agents + databases fit
| Agents | Databases |
|---|---|
| Interpret open-ended questions, show comprehension, explain in plain language | Only remember things; deterministic |
| **Can't remember anything** (like *Memento*), non-deterministic | Can't reason or interpret |
→ **Mirror-image strengths.** And if you're on the modern data stack, there's nothing new to buy.

### Unstructured data: use the warehouse's vector index
- **No separate vector DB needed.** All the major data platforms have built-in vector indexes.
- **One system means hybrid queries**: semantic search plus structured filters in one SQL statement.
- Text columns handle big blobs fine. You don't need to push every long string to S3.

## Demo: F1 Analyst Agent (~5 hours to build)
**Data:**
- **OpenF1 API** for structured data, including detailed car telemetry.
- **F1 website** for unstructured data: rules, glossary, post-race press-conference transcripts.

**Pipeline:**
1. **Connectors:** two custom connectors written by **Codex using the Fivetran Connector SDK** (with a connector-SDK skill). "Don't write it yourself; have your agent use the SDK."
2. **Land in BigQuery:** source schema.
3. **dbt models:** normalize funky API output (normalized schema), and **incrementally vectorize** the glossary/rules/transcripts and create **vector indexes**, all as regular dbt SQL plus Jinja config.
4. **`agents` schema:** tables / columns / joins descriptions over ~30 normalized tables.
5. **Agent:** Gemini in Google Cloud for convenience, but any agent works. System prompt: read `agents.root`.
6. **Evals in CI:** questions with known answers (10 options, one correct), like performance benchmarks to catch regressions.

**Example hybrid query** ("what did people say about tire problems in 2025?"): `VECTOR_SEARCH` over transcripts for "tire problems", plus a structured filter for **post-race transcripts in 2025**. He says most real questions look like this.

**Agent behavior in the demo:**
- Reads the `agents` tables, runs **small reconnaissance queries** to probe the data, asks a **clarifying question** ("most improved" → positions gained), then writes a join-heavy query like a human analyst. Answer: **Lance Stroll** (most improved is a backhanded compliment).
- "Toughest corners this season" combined **crash data with press-conference transcripts**.
- "Handsomest driver": first refused, then after pushing said Charles Leclerc.

## Build Story
About **2 hours** of agent-driven building without looking at the code. After giving the talk once, he spent **~3 hours** adding architecture and cleanup.

## Key Takeaways
- **The data team should own AI context.** The skills that made them good at analytics make them good at context.
- **Build on the existing warehouse plus modeled data.** Don't let agents roam source systems via MCP.
- **Store the map in the database** (`agents.root` + descriptions). Keep the system prompt minimal.
- **Use the warehouse's built-in vector search** for unstructured data, and write hybrid SQL.
- **Use standard components and avoid walled gardens.** "Agents and databases are really all you need."
- **Keep definitions in code** (dbt), so agents can write and maintain them too.
- **The pattern gets better as models get smarter**, because it puts the model in charge instead of over-engineering a context layer.

## Related
- [[aws-context-ontology-accelerator]]
- [[jit-ontologies]]
- [[Database Design]]
- [[domain-specific-agents]]
- [[cfo-agent-claude]]
