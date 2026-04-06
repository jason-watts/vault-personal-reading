---
title: "LLM Fundamentals"
type: concept
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, llm, fundamentals]
---

# LLM Fundamentals

The core mechanics of how large language models work: next-token prediction, sampling, and the nature of "hallucination."

## Next-Token Prediction

An LLM is a function that takes a sequence of tokens and outputs a probability distribution over what token comes next. That's it. Everything else — conversations, reasoning, code generation — emerges from this single mechanism.

In microgpt: the model outputs 27 logits (one per possible token), softmax converts them to probabilities, and one token is sampled. That token is fed back as input, and the process repeats.

In ChatGPT: the system prompt, your message, and the model's reply are all just tokens in a sequence. The model is completing the document one token at a time.

## Temperature

Controls randomness during sampling. Before softmax, logits are divided by temperature:

- **Temperature = 1.0** — sample directly from the learned distribution
- **Temperature < 1.0** (e.g. 0.5) — sharpen the distribution, more conservative/predictable
- **Temperature → 0** — always pick the most likely token (greedy decoding)
- **Temperature > 1.0** — flatten the distribution, more diverse but less coherent

microgpt uses temperature 0.5 for inference.

## Hallucination

> "The model generates tokens by sampling from a probability distribution. It has no concept of truth — it only knows what sequences are statistically plausible given the training data."

microgpt "hallucinating" a name like "karia" is the same phenomenon as ChatGPT confidently stating a false fact. Both are plausible-sounding completions that happen not to be real. The mechanism is identical — only the stakes differ.

## Understanding

> "No magic is happening. The model is a big math function that maps input tokens to a probability distribution over the next token."

Whether this constitutes "understanding" is philosophical. The mechanism is fully contained in the code. The model learns a probability distribution that reflects statistical regularities in the training data — not explicit rules.

## Related

- [Tokenization](concept-tokenization.md) — what the model predicts over
- [Transformer Architecture](concept-transformer-architecture.md) — the math function doing the prediction
- [Training Dynamics](concept-training-dynamics.md) — how the model learns the distribution
- [Scaling](concept-scaling.md) — how this same loop scales to ChatGPT
- [LLM as Maintainer](concept-llm-as-maintainer.md) — next-token prediction repurposed for knowledge base maintenance
- [microgpt](entity-microgpt.md) — implementation
