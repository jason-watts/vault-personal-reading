---
title: "Memex"
type: entity
sources: ["as-we-may-think.md", "llm-wiki.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [history, knowledge-management, vision]
---

# Memex

A hypothetical device proposed by [Vannevar Bush](author-vannevar-bush.md) in his 1945 essay [As We May Think](summary-as-we-may-think.md). A personal, mechanized knowledge store.

> "A memex is a device in which an individual stores all his books, records, and communications, and which is mechanized so that it may be consulted with exceeding speed and flexibility. It is an enlarged intimate supplement to his memory."

## Physical Description

A desk with:
- Slanting translucent screens for projected reading
- Keyboard, buttons, and levers
- Microfilm storage (5,000 pages/day for hundreds of years)
- Transparent platen for scanning handwritten notes and photos
- Levers for paging through material at variable speeds

## How It Works

1. **Storage** — most content purchased on microfilm (books, periodicals, newspapers). Direct entry via platen for notes and photos.
2. **Retrieval** — tap a code on the keyboard, title page appears. Mnemonic codes for frequent items. Levers to page forward/backward at 1x, 10x, or 100x speed.
3. **Associative trails** — the key innovation. Any item can be linked to any other. The user builds named trails through the material. Trails persist, can be reviewed, and can be shared. See [Associative Trails](concept-associative-trails.md).

## Bush's Example

A researcher studying why the Turkish bow outperformed the English long bow in the Crusades:
- Starts in an encyclopedia, finds a sketchy article
- Links it to a pertinent item in a history book
- Branches to textbooks on elasticity and physical constants
- Inserts his own longhand analysis
- Years later, recalls the entire trail for a conversation with a friend
- Photographs the trail and shares it

## Connection to LLM Wiki

Karpathy's [LLM Wiki](summary-llm-wiki.md) is the closest modern realization of Bush's vision:

| Aspect | Memex | LLM Wiki |
|--------|-------|----------|
| Storage | Microfilm | Markdown files |
| Navigation | Associative trails | Cross-referenced wiki links |
| Trail building | Manual (user links items) | Automated ([LLM as maintainer](concept-llm-as-maintainer.md)) |
| Sharing | Photograph and pass | Git push |
| The unsolved problem | Who maintains the trails? | The LLM does |

## Related

- [Associative Trails](concept-associative-trails.md) — the key innovation
- [Information Overload](concept-information-overload.md) — the problem it solves
- [LLM as Maintainer](concept-llm-as-maintainer.md) — the missing piece
- [Knowledge Compounding](concept-knowledge-compounding.md) — what the Memex enables
- [Summary: As We May Think](summary-as-we-may-think.md) — the full essay
- [Summary: LLM Wiki](summary-llm-wiki.md) — the modern descendant
