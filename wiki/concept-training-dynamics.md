---
title: "Training Dynamics"
type: concept
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, optimization]
---

# Training Dynamics

The process of iteratively adjusting model parameters to minimize a loss function. The training loop: forward pass → compute loss → backward pass → update parameters.

## Loss Function

**Cross-entropy loss**: the negative log probability of the correct next token.

- If the model assigns probability 1.0 to the correct token → loss is 0 (perfect)
- If the model assigns probability near 0 → loss approaches infinity (very wrong)
- Loss measures "how surprised the model is by what actually comes next"

In microgpt, loss starts at ~3.3 (random guessing: -ln(1/27) ≈ 3.3) and drops to ~2.37 over 1,000 steps.

## Adam Optimizer

More sophisticated than basic gradient descent (`p -= lr * grad`). Adam maintains two running averages per parameter:

- **m** (first moment) — mean of recent gradients (momentum, like a rolling ball)
- **v** (second moment) — mean of recent squared gradients (adapts learning rate per parameter)
- **Bias correction** — `m_hat` and `v_hat` account for zero initialization warmup

Parameters: `learning_rate=0.01, beta1=0.85, beta2=0.99`

## Learning Rate Schedule

microgpt uses linear decay: `lr_t = lr * (1 - step/num_steps)`. The learning rate starts at 0.01 and decreases to 0 over training. This allows large updates early (when the model knows nothing) and fine-grained adjustments later.

## Production Scale

At scale, optimization becomes its own discipline:
- Mixed precision (bfloat16, fp8) for efficiency
- Gradient accumulation across large batches (millions of tokens per step)
- Scaling laws (Chinchilla) guide compute allocation between model size and training tokens
- Wrong hyperparameters at scale waste millions of dollars of compute
- Teams run smaller-scale experiments to predict settings before full training runs

## Related

- [Autograd and Backpropagation](concept-autograd-backpropagation.md) — how gradients are computed
- [Transformer Architecture](concept-transformer-architecture.md) — the model being optimized
- [Scaling](concept-scaling.md) — how training changes at production scale
- [microgpt](entity-microgpt.md) — implementation
