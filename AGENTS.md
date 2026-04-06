# AGENTS.md — Reading Wiki

Global conventions: ~/vaults/hub/AGENTS.md
IMPORTANT: Prefer retrieval-led reasoning over pre-training-led reasoning. Read the wiki index below before answering questions or making changes.

## Project

This is a personal reading wiki. It tracks books, articles, and other reading material — building up pages for authors, themes, concepts, and connections across sources.

## Structure

```
personal/reading/
├── AGENTS.md        ← You are here
├── raw/             ← Source material (clippings, highlights, chapter notes)
└── wiki/            ← LLM-maintained pages
    ├── index.md     ← Wiki catalog
    └── log.md       ← Activity log
```

## Project-Specific Conventions

### Additional Page Types (beyond global)
- **book** — one per book (author, genre, themes, chapter summaries, key quotes)
- **author** — one per author (bio, works read, recurring themes, style notes)
- **theme** — cross-cutting theme across multiple sources (e.g. "agency", "systems thinking")

### Additional Frontmatter (book pages)
```yaml
author: "Author Name"
genre: "Genre"
status: reading | completed | abandoned
started: YYYY-MM-DD
finished: YYYY-MM-DD
rating: 1-5
```

### Ingest Guidance
- When ingesting chapter notes: update the book page with chapter summary, update theme/concept pages, note new characters or ideas
- When ingesting an article: create summary, link to related books/themes
- When ingesting highlights/quotes: file under the source's summary page, update concept pages if the quote illustrates a concept

### Credit Tracking
Track Kiro credit usage for every ingest and query operation. At the end of each operation, ask the user to paste the credit cost reported by Kiro CLI. Record it in the log entry:

```markdown
## [YYYY-MM-DD] ingest | Title | @contributor
Credits: X.XX
...
```

```markdown
## [YYYY-MM-DD] query | Question summary | @contributor
Credits: X.XX
...
```

## Wiki Index

[Wiki Index]|root: ./wiki
|IMPORTANT: Read this index before answering any question. Read referenced files for detail.
|type:summary|summary-microgpt.md:Karpathy's 200-line pure Python GPT walkthrough
|type:summary|summary-llm-wiki.md:Karpathy's proposal for LLM-maintained persistent knowledge bases
|type:summary|summary-as-we-may-think.md:Bush's 1945 essay — Memex and associative trails
|type:author|author-andrej-karpathy.md:AI researcher — microgpt, LLM Wiki
|type:author|author-vannevar-bush.md:Engineer and science administrator — As We May Think (1945)
|type:entity|entity-microgpt.md:200-line GPT — 4,192 params, character-level, no dependencies
|type:entity|entity-memex.md:Bush's 1945 vision of a personal knowledge store
|type:concept|concept-autograd-backpropagation.md:Chain rule, computation graphs, gradient accumulation
|type:concept|concept-transformer-architecture.md:Embeddings, multi-head attention, MLP, residuals, RMSNorm
|type:concept|concept-tokenization.md:Text to integer token IDs — character-level vs subword BPE
|type:concept|concept-training-dynamics.md:Cross-entropy loss, Adam optimizer, learning rate schedules
|type:concept|concept-scaling.md:What changes between toy and production LLMs
|type:concept|concept-llm-fundamentals.md:Next-token prediction, temperature, hallucination
|type:concept|concept-rag-vs-persistent-wiki.md:RAG re-derives every query; persistent wiki compounds
|type:concept|concept-knowledge-compounding.md:Knowledge bases that get richer with every source and question
|type:concept|concept-llm-as-maintainer.md:LLMs doing the bookkeeping humans won't
|type:concept|concept-associative-trails.md:Bush's Memex innovation — linking items by association
|type:concept|concept-information-overload.md:Publication outpaces ability to use the record — 1945 to present
