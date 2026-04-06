---
title: "Scaling"
type: concept
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, scaling]
---

# Scaling

What changes between a toy implementation (microgpt) and a production LLM (ChatGPT). The core algorithm is the same — everything else is efficiency.

## The Scaling Ladder

| Component | microgpt | Production |
|-----------|----------|------------|
| Data | 32K names | Trillions of tokens (web, books, code) |
| Tokenizer | Character-level (27 tokens) | BPE subword (~100K tokens) |
| Autograd | Scalar `Value` in Python | Tensor ops on GPU/TPU (PyTorch, CUDA) |
| Architecture | 4,192 params, 1 layer | Hundreds of billions of params, 100+ layers |
| Training | 1 doc/step, 1,000 steps | Millions of tokens/step, months on thousands of GPUs |
| Optimization | Adam, linear LR decay | Mixed precision, scaling laws, extensive hyperparameter search |
| Post-training | None | SFT (supervised fine-tuning) + RL (reinforcement learning) |
| Inference | Sequential Python | Batching, KV cache paging, speculative decoding, quantization |

## Key Insight

> "None of them alter the core algorithm and the overall layout, but they are what makes it actually work at scale."

The algorithmic essence fits in 200 lines. Everything else is engineering to make it fast, efficient, and useful.

## Post-Training (not in microgpt)

The pretrained model is a document completer, not a chatbot. Two stages turn it into ChatGPT:

1. **SFT** — swap training documents for curated conversations, keep training. Algorithmically nothing changes.
2. **RL** — model generates responses, they get scored (by humans or judge models), model learns from feedback. Still training on documents, but documents now contain the model's own tokens.

## Inference at Scale

Serving millions of users requires: request batching, KV cache management and paging (vLLM), speculative decoding, quantization (int8/int4), multi-GPU distribution. Still predicting the next token — just faster.

## Related

- [Transformer Architecture](concept-transformer-architecture.md) — what gets scaled up
- [Training Dynamics](concept-training-dynamics.md) — how optimization changes at scale
- [LLM Fundamentals](concept-llm-fundamentals.md) — the core loop that stays the same
- [microgpt](entity-microgpt.md) — the minimal implementation
