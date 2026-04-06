---
title: "RAG vs Persistent Wiki"
type: concept
sources: ["llm-wiki.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [llm, knowledge-management, architecture]
---

# RAG vs Persistent Wiki

Two approaches to LLM-powered knowledge bases. The distinction is whether knowledge is re-derived on every query or compiled once and kept current.

## RAG (Retrieval-Augmented Generation)

Upload documents → LLM retrieves relevant chunks at query time → generates answer.

- Knowledge is rediscovered from scratch on every question
- No accumulation — ask a subtle question requiring synthesis of five documents, and the LLM pieces it together every time
- Nothing is built up between queries
- Examples: NotebookLM, ChatGPT file uploads, most RAG systems

## Persistent Wiki

LLM incrementally builds and maintains a structured, interlinked wiki between you and the raw sources.

- Knowledge is compiled once and kept current
- Cross-references are already there
- Contradictions have already been flagged
- Synthesis already reflects everything you've read
- The wiki gets richer with every source and every question — [knowledge compounds](concept-knowledge-compounding.md)

## The Key Difference

> "The wiki is a persistent, compounding artifact."

RAG treats documents as a static retrieval corpus. The wiki treats them as inputs to an evolving knowledge structure. The wiki is the intermediate representation between raw sources and answers.

## When RAG Is Sufficient

- One-off questions against a document set
- No need for accumulated synthesis
- Sources don't interact or contradict each other

## When a Wiki Wins

- Building knowledge over weeks or months
- Sources interact, contradict, or build on each other
- You want the LLM's synthesis to persist and improve
- Multiple people need to share accumulated knowledge

## Related

- [Knowledge Compounding](concept-knowledge-compounding.md) — why the wiki gets better over time
- [LLM as Maintainer](concept-llm-as-maintainer.md) — who does the work
- [Summary: LLM Wiki](summary-llm-wiki.md) — the full proposal
