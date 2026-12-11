---
tags: [Ontology, Knowledge-Graph, AWS, Agents, MCP, Semantic-Layer, Governed-Metrics, OWL, SHACL, SPARQL]
source: https://www.youtube.com/watch?v=vW82N1Jrt7o
channel: Martin Ristov
speaker: Martin Ristov (AI Technologist, AWS)
title: "Context Ontology Accelerator by AWS, as I understand it"
length: ~36 min
---

# AWS Context Ontology Accelerator (COA)

## Overview
**COA** is an **open-source AWS accelerator** that helps organizations build an **ontology of their business**: a machine-readable model of products, customers, policies, and rules. With it, AI agents can make **accurate, consistent, explainable, auditable** decisions.

**The flow:**
1. Connect structured and unstructured sources.
2. AI drafts the ontology.
3. **Human domain experts review and approve every element.**
4. The result is stored in a **knowledge graph you own**, in **open standards**.
5. Agents consume it via **MCP**.

## The Problem: Agents Guessing Meaning
- Agents connect to sprawling data: decades-old warehouses, lakes, PDFs, decks, data on and off AWS.
- **Example:** "How many claims are open?" The table has `claim_status_code` *and* `claim_close_date`. Which defines "open"? Both look valid. **A human should decide once**, not let the LLM guess on every query.
- It gets worse as questions get harder: "Which three coverage types have the most claims?" needs joins across sources. Policy questions need unstructured documents.
- **Goal:** shared meaning across all agents, with **no answer drift**.

## Three Steps: Scan → Model → Serve

### 1. Scan (connect the data estate)
- **Only metadata flows into COA.** Data stays in its source, and COA stores pointers, not copies.
- Structured sources today: **AWS Glue Data Catalog** (column names, types, primary and foreign keys).
- **AI enrichment** (opt-in): infers synonyms and glossary terms, and **infers keys and relationships** (e.g. claim → catastrophe at 95% confidence).
- Everything AI-generated is flagged for the **data steward**: the SME (subject-matter expert) who accepts, rejects, or edits each inference (e.g. "an open claim is one where `claim_closed_at` is empty, including reopened claims").
- **Unstructured sources** (S3, uploads): text extraction, then chunking (configurable), then **entity extraction**. The output goes to a **lexical graph** in **Amazon Neptune**, with **embeddings in OpenSearch**.
- **Namespaces** logically separate use cases and org boundaries.

### 2. Model (build the ontology)
> An ontology is a **model of your business**, not a model of your tables.

- **Classes**: the things in the business (Claim, Policy, Loan, Account, Branch).
- **Relationships**: a claim *is covered by* a policy; a loan *is carried by* an account and *originates at* a branch.
- **Rules / constraints**: every claim must have an ID; a person has only one mother and one father. They act as **guardrails on incoming data**, and violations are flagged.

**Open-standards stack:**
| Role | Standard |
|---|---|
| **Dictionary**: what things are | **OWL** |
| **Address book**: where things live (ontology ↔ tables/columns) | **R2RML** mappings |
| **Rules / guardrails** | **SHACL** |
| **Query language** over the ontology | **SPARQL** |
| **Governed metrics interchange** | **OSI** (Open Semantic Interchange, incubating) |
| Ontology import format | **Turtle** (`.ttl`) |

#### Induction: AI drafts the ontology
- **Table-to-ontology**: relational tables become OWL classes, and columns become properties.
- **Lexical-graph induction**: for unstructured data.
- Grounds against **pre-built ontologies**: **FOAF** (people and social), **FIBO** (finance and insurance), **schema.org**. You can also upload your own Turtle file.
- Each class gets a **confidence score**, and thresholds are configurable:
  - **High:** grounded to a known ontology (e.g. `ContractParty` from FIBO).
  - **Ambiguous:** a low score or a tie between ontologies, so the steward decides.
  - **Novel:** can't be grounded, so the steward decides.
- The steward accepts one **proposal**, which is published to Neptune as the **ontology graph**.

### 3. Serve (query without copying)
**Virtual Knowledge Graph (VKG) via Ontop:**
```
Agent question
  → SPARQL against the ontology (no table names)
  → Ontop rewrites it to SQL using R2RML mappings  (no LLM call)
  → SQL runs at each underlying source, joins happen there
  → Answer          (nothing copied)
```

#### Governed metrics
- A **definition written once** (e.g. *open claim count*, *total premiums*) with a **fixed SQL query**, plus a name, description, and **synonyms** for matching differently phrased questions.
- A matching question **runs that SQL every time**, with **no LLM inference**.
- **Import existing metric definitions via OSI** to reuse prior investment.

## Tiered Retrieval (most → least deterministic)
| Tier | Path | AI involved? |
|---|---|---|
| **1. Metric match** | Question matches a governed metric → run its SQL | **None** |
| **2. Ontology-grounded SQL** | No full metric match: embed the question, find similar ontology classes, LLM writes SQL guided by the ontology (which tables to join), run it, merge with any metric results | Yes, grounded |
| **3. Unstructured (Graph RAG, beta)** | Retrieve passages from the lexical graph | Yes, but **every passage is cited** |

## Security Layers
- **Cedar policies** (the AWS policy language): who can do what.
- **SQL firewall**: **row-level-security-style** enforcement that **carries user identity downstream** to the data stores.
- **Full audit logging**, including denied attempts.
- **Bedrock Guardrails** (optional, off by default): input and output filtering and masking.

## Access: Console Playground + MCP Server
- **Console chat** shows the full **trace / "receipt"**: which tier answered and which security filters it passed.
- **MCP server (6 tools at recording time):** 2 for discovering what COA knows, and the rest for querying. The ones named in the demo:
  - `list_metrics` finds a governed metric, then `query` runs it (tier 1).
  - `describe_schema` returns the matching ontology classes. The model writes SQL, then `query` runs it (tier 2).
  - RAG retrieval returns cited passages (tier 3).
  - **Agentic retrieve**: ask a high-level business question and let COA handle traversal. Lower-level tools return raw SPARQL or traversals for custom pipelines.
- The console provides copy-paste MCP configs for popular clients, and sign-in is required.
- **Denied example:** schema lookup succeeds, but the user lacks data access, so the **SQL firewall blocks the query** and logs it.

## Key Takeaways
- **Decide meaning once, as humans.** Don't let LLMs re-infer business definitions per query.
- **Metadata in, data stays put.** The virtual knowledge graph (Ontop + R2RML) queries sources in place.
- **AI drafts, stewards approve**, with confidence scores routing human attention.
- **Determinism ladder:** governed metric (no LLM) → ontology-grounded SQL → cited RAG.
- **Open standards** (OWL, SHACL, SPARQL, R2RML, OSI) make the model portable beyond COA.
- COA is on GitHub. The demo repo wasn't public at recording time.

## Related
- [[jit-ontologies]]
- [[Graphify-for-Agents]]
- [[domain-specific-agents]]
- [[mcp-reshaping-oauth]]
