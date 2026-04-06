---
title: "Tokenization"
type: concept
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, fundamentals]
---

# Tokenization

The process of converting text into a sequence of integer token IDs that a neural network can process, and back again. Neural networks work with numbers, not characters.

## In microgpt

The simplest possible tokenizer: each unique character gets an integer ID.

- 26 lowercase letters (a-z) → IDs 0-25
- 1 special BOS (Beginning of Sequence) token → ID 26
- Total vocabulary: 27 tokens

The name "emma" becomes `[BOS, e, m, m, a, BOS]`. BOS wraps each document, telling the model where sequences start and end.

The integer values themselves have no meaning — they're just distinct symbols. "Instead of 0, 1, 2 they might as well be different emoji."

## Production Tokenizers

Production models use **subword tokenizers** like BPE (Byte Pair Encoding), used by GPT-4 via tiktoken:

- Learn to merge frequently co-occurring character sequences into single tokens
- Common words like "the" become a single token
- Rare words get broken into pieces
- Vocabulary of ~100K tokens
- Much more efficient: the model sees more content per position

## Why It Matters

Tokenization determines:
- **Vocabulary size** — how many possible outputs the model chooses from at each step
- **Sequence length** — how many tokens fit in the context window
- **Efficiency** — subword tokens pack more information per position than characters

## Related

- [Transformer Architecture](concept-transformer-architecture.md) — token IDs feed into embedding tables
- [LLM Fundamentals](concept-llm-fundamentals.md) — next-token prediction operates over these tokens
- [microgpt](entity-microgpt.md) — implementation
