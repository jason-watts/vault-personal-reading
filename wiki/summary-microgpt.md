---
title: "Summary: microgpt"
type: summary
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, llm, education]
---

# Summary: microgpt

A blog post by [Andrej Karpathy](author-andrej-karpathy.md) walking through [microgpt](entity-microgpt.md), a 200-line pure Python implementation of a GPT with zero dependencies. The post is both a technical guide and an educational artifact — the culmination of Karpathy's micrograd → makemore → nanogpt progression toward simplifying LLMs to their bare essentials.

## Key Points

- microgpt contains the complete algorithmic content of training and inferencing a GPT: dataset, tokenizer, autograd engine, GPT-2-like architecture, Adam optimizer, training loop, and inference loop
- Trains on 32,000 names and learns to generate plausible new names (e.g. "kamon", "karai", "vialan")
- 4,192 parameters vs GPT-2's 1.6 billion — same algorithm, different scale
- The post includes a detailed "Real stuff" section mapping each component to its production equivalent

## Concepts Covered

- [Autograd and Backpropagation](concept-autograd-backpropagation.md) — a `Value` class implementing the chain rule from scratch
- [Transformer Architecture](concept-transformer-architecture.md) — embeddings, multi-head attention, MLP, residual connections
- [Tokenization](concept-tokenization.md) — character-level tokenizer as simplest case, with context on production BPE
- [Training Dynamics](concept-training-dynamics.md) — cross-entropy loss, Adam optimizer, learning rate decay
- [Scaling](concept-scaling.md) — what changes between toy and production LLMs
- [LLM Fundamentals](concept-llm-fundamentals.md) — next-token prediction, temperature, hallucination

## Progression

The article recommends building up through six files (`train0.py` through `train5.py`), each adding one layer: bigram table → MLP with manual gradients → autograd → attention → multi-head + layers → Adam optimizer.

## Source

- URL: https://karpathy.github.io/2026/02/12/microgpt/
- Code: https://gist.github.com/karpathy/8627fe009c40f57531cb18360106ce95
- Colab: https://colab.research.google.com/drive/1vyN5zo6rqUp_dYNbT4Yrco66zuWCZKoN
