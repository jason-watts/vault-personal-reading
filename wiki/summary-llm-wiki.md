---
title: "Summary: LLM Wiki"
type: summary
sources: ["llm-wiki.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [llm, knowledge-management, workflow]
---

# Summary: LLM Wiki

A proposal by [Andrej Karpathy](author-andrej-karpathy.md) for building personal knowledge bases using LLMs. The core idea: instead of [RAG](concept-rag-vs-persistent-wiki.md) (re-derive knowledge every query), the LLM incrementally builds and maintains a persistent, interlinked wiki. [Knowledge compounds](concept-knowledge-compounding.md) with every source added and every question asked.

## The Pattern

The human curates sources and asks questions. The [LLM does the maintenance](concept-llm-as-maintainer.md) — summarizing, cross-referencing, filing, and bookkeeping.

## Three Layers

1. **Raw sources** — immutable collection of source documents. LLM reads but never modifies.
2. **The wiki** — LLM-generated markdown files. Summaries, entity pages, concept pages, cross-references. LLM owns this entirely.
3. **The schema** — configuration (AGENTS.md/CLAUDE.md) defining conventions, page types, workflows. Human and LLM co-evolve this.

## Three Operations

- **Ingest** — drop a source, LLM reads it, discusses takeaways, writes/updates ~10-15 wiki pages, updates index and log
- **Query** — ask a question, LLM reads index → relevant pages → synthesizes answer. Good answers filed back as new pages.
- **Lint** — periodic health check: contradictions, stale claims, orphan pages, missing cross-references, data gaps

## Key Infrastructure

- **index.md** — content-oriented catalog of all wiki pages. LLM reads this first to navigate.
- **log.md** — chronological append-only record of all operations.
- **Optional CLI tools** — search engine (e.g. qmd) for scaling beyond ~100 sources.

## Use Cases

Personal (health, reading, self-improvement), research, reading a book (fan-wiki style), business/team (fed by Slack, meeting transcripts, project docs), competitive analysis, trip planning, course notes.

## Historical Connection

Related to Vannevar Bush's [Memex](entity-memex.md) (1945) — a personal knowledge store with associative trails. Bush's vision was closer to this than to what the web became. The part he couldn't solve was who does the maintenance. The LLM handles that.

## Source

- URL: https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f
