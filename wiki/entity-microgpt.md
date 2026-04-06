---
title: "microgpt"
type: entity
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, llm, project]
---

# microgpt

A single-file, 200-line pure Python GPT implementation with no dependencies. Created by [Andrej Karpathy](author-andrej-karpathy.md).

## Specs

| Attribute | Value |
|-----------|-------|
| Language | Python (pure, no imports beyond stdlib) |
| Lines of code | 200 |
| Parameters | 4,192 |
| Vocabulary | 27 (a-z + BOS) |
| Context length | 16 tokens |
| Embedding dim | 16 |
| Attention heads | 4 |
| Layers | 1 |
| Training steps | 1,000 |
| Training data | 32,000 names |
| Training time | ~1 minute on a MacBook |

## Components

1. **Dataset loader** — reads names from a text file
2. **Character tokenizer** — maps characters to integer IDs
3. **Autograd engine** — `Value` class with forward/backward ([concept](concept-autograd-backpropagation.md))
4. **GPT architecture** — embeddings, multi-head attention, MLP, RMSNorm, residuals ([concept](concept-transformer-architecture.md))
5. **Adam optimizer** — with momentum, adaptive learning rates, bias correction
6. **Training loop** — forward pass → loss → backward → update
7. **Inference loop** — temperature-controlled autoregressive sampling

## What It Demonstrates

microgpt proves that the core algorithm of LLMs fits in 200 lines. Everything between this and ChatGPT is efficiency and scale — not new algorithms. See [Scaling](concept-scaling.md).
