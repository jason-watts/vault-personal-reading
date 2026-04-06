# Reading Wiki

A personal LLM-maintained wiki for tracking books, articles, and reading material. Built on the [LLM Wiki pattern](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f).

## Structure

```
reading/
├── AGENTS.md    ← LLM instructions + compressed wiki index
├── raw/         ← Source material (clippings, highlights, chapter notes)
└── wiki/        ← LLM-maintained pages (summaries, authors, concepts)
```

## Current Stats

- **Sources:** 3
- **Wiki pages:** 18
- **Authors:** Andrej Karpathy, Vannevar Bush
- **Topics:** LLM internals, knowledge management, information architecture

## Usage

Open as an Obsidian vault. Drop sources in `raw/`, tell your LLM agent to ingest them. Ask questions against the wiki. See `AGENTS.md` for workflow details.
