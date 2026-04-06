---
title: "Knowledge Compounding"
type: concept
sources: ["llm-wiki.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [knowledge-management, principles]
---

# Knowledge Compounding

The idea that a knowledge base should get richer with every interaction — not just every source added, but every question asked.

## How It Works

Each ingest touches ~10-15 wiki pages: a new summary, updated entity pages, new cross-references, flagged contradictions. The next ingest builds on that foundation. The 50th source benefits from the context of the previous 49.

Queries compound too. A good answer — a comparison, an analysis, a connection discovered — can be filed back into the wiki as a new page. Explorations don't vanish into chat history. They become part of the knowledge base.

## Why It Matters

Without compounding, knowledge work is linear: each question starts from scratch. With compounding, it's exponential: each source and each question makes every future interaction richer.

This is why [RAG falls short](concept-rag-vs-persistent-wiki.md) — it re-derives on every query. Nothing accumulates between sessions.

## What Enables It

- **Persistent wiki structure** — pages that survive between sessions
- **Cross-references** — connections between ideas are as valuable as the ideas themselves
- **Index and log** — the LLM can see what already exists before adding new material
- **Filing query results** — explorations become permanent knowledge

## The Maintenance Problem

Knowledge bases compound only if they're maintained. Humans abandon wikis because maintenance burden grows faster than value. [LLMs solve this](concept-llm-as-maintainer.md) — the cost of maintenance is near zero.

## Historical Roots

[Vannevar Bush](author-vannevar-bush.md) described this problem in 1945: [information overload](concept-information-overload.md) means knowledge is lost because we can't navigate the record. His [Memex](entity-memex.md) with [associative trails](concept-associative-trails.md) was an early vision of compounding knowledge — each trail built on previous trails, and trails could be shared. The missing piece was automation of trail maintenance.

## Related

- [RAG vs Persistent Wiki](concept-rag-vs-persistent-wiki.md) — the architectural choice that enables compounding
- [LLM as Maintainer](concept-llm-as-maintainer.md) — what makes compounding sustainable
- [Summary: LLM Wiki](summary-llm-wiki.md) — the full proposal
