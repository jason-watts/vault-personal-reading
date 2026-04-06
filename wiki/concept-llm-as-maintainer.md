---
title: "LLM as Maintainer"
type: concept
sources: ["llm-wiki.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [llm, knowledge-management, workflow]
---

# LLM as Maintainer

The insight that the tedious part of maintaining a knowledge base is not the reading or thinking — it's the bookkeeping. LLMs are uniquely suited to this role.

## What the LLM Does

- Summarizing sources
- Cross-referencing new information with existing pages
- Updating entity and concept pages when new data arrives
- Flagging contradictions between sources
- Maintaining the index and log
- Keeping everything consistent across dozens of pages
- Touching 10-15 files in a single ingest pass

## What the Human Does

- Curating sources (deciding what to read)
- Directing the analysis (what to emphasize)
- Asking good questions
- Thinking about what it all means

## Why This Division Works

> "Humans abandon wikis because the maintenance burden grows faster than the value. LLMs don't get bored, don't forget to update a cross-reference, and can touch 15 files in one pass."

The cost of maintenance drops to near zero. The wiki stays maintained because the grunt work is automated. This is what makes [knowledge compounding](concept-knowledge-compounding.md) sustainable.

## The Analogy

From the LLM Wiki proposal:
> "Obsidian is the IDE; the LLM is the programmer; the wiki is the codebase."

The human browses and directs. The LLM writes and maintains. The wiki is the persistent artifact.

## Historical Precedent

Vannevar Bush's [Memex](entity-memex.md) (1945) envisioned a personal knowledge store with [associative trails](concept-associative-trails.md). His vision was closer to the LLM Wiki than to what the web became — private, actively curated, with connections as valuable as documents. Bush even predicted "a new profession of trail blazers, those who find delight in the task of establishing useful trails through the enormous mass of the common record." The LLM is that trail blazer — building and maintaining cross-references that no human would have the patience to keep current.

## Related

- [Knowledge Compounding](concept-knowledge-compounding.md) — what maintenance enables
- [RAG vs Persistent Wiki](concept-rag-vs-persistent-wiki.md) — the architecture that needs maintaining
- [LLM Fundamentals](concept-llm-fundamentals.md) — the underlying mechanism (next-token prediction repurposed as wiki maintenance)
- [Summary: LLM Wiki](summary-llm-wiki.md) — the full proposal
