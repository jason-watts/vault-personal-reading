---
title: "Transformer Architecture"
type: concept
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, architecture]
---

# Transformer Architecture

The neural network architecture behind GPTs. A repeating structure of attention (communication between tokens) and MLP (computation per token) on a residual stream.

## Components (as seen in microgpt)

### Embeddings
Each token ID and position ID look up a learned vector from embedding tables (`wte`, `wpe`). These are added together, giving the model a representation encoding both *what* the token is and *where* it is. Modern LLMs often replace learned position embeddings with RoPE (Rotary Position Embeddings).

### Multi-Head Attention
The only place where tokens communicate across positions. Each token produces:
- **Query (Q)** — "what am I looking for?"
- **Key (K)** — "what do I contain?"
- **Value (V)** — "what do I offer if selected?"

Dot product of Q and K determines attention weights (how much each past token matters). Weighted sum of V produces the output. Multiple heads run in parallel, each attending to different aspects.

The KV cache stores keys and values from previous positions so they don't need to be recomputed. In microgpt this is explicit; in production it's hidden inside vectorized attention.

### MLP (Multilayer Perceptron)
A two-layer feed-forward network: project up to 4× embedding dimension, apply nonlinearity (ReLU in microgpt, GeLU or gated activations in production), project back down. This is where per-token "thinking" happens — fully local to each position.

### Residual Connections
Both attention and MLP add their output back to their input. This lets gradients flow directly through the network and makes deeper models trainable.

### RMSNorm
Rescales vectors to unit root-mean-square. Stabilizes training by preventing activations from growing or shrinking through layers. Simpler variant of LayerNorm used in original GPT-2.

## microgpt vs Production

| Aspect | microgpt | Production LLMs |
|--------|----------|-----------------|
| Embedding dim | 16 | 10,000+ |
| Layers | 1 | 100+ |
| Heads | 4 | 64+ |
| Parameters | 4,192 | Hundreds of billions |
| Normalization | RMSNorm | RMSNorm |
| Activation | ReLU | GeLU, SwiGLU |
| Position encoding | Learned | RoPE |
| Attention variant | Standard | GQA (Grouped Query Attention) |

The core structure — attention + MLP interspersed on a residual stream — is preserved across all scales.

## Related

- [Autograd and Backpropagation](concept-autograd-backpropagation.md) — how gradients flow through this architecture
- [Tokenization](concept-tokenization.md) — what feeds into the embeddings
- [Scaling](concept-scaling.md) — what changes at production scale
- [microgpt](entity-microgpt.md) — implementation
