---
title: "Autograd and Backpropagation"
type: concept
sources: ["microgpt.md"]
created: 2026-04-06
updated: 2026-04-06
updated-by: jason.watts
tags: [machine-learning, fundamentals]
---

# Autograd and Backpropagation

Automatic differentiation (autograd) computes gradients — for each parameter in a model, it answers: "if I nudge this number, does the loss go up or down, and by how much?"

## Core Idea

Every math operation is a "lego block" that knows two things:
1. How to compute its output (forward pass)
2. How its output changes with respect to each input (local gradient)

Backpropagation chains these local gradients together using the **chain rule** to compute the gradient of the final loss with respect to every parameter.

## The Chain Rule (Karpathy's Analogy)

> "If a car travels twice as fast as a bicycle and the bicycle is four times as fast as a walking man, then the car travels 2 × 4 = 8 times as fast as the man."

You multiply rates of change along the path. That's the chain rule.

## In microgpt

The `Value` class wraps a scalar and tracks how it was computed. Six operations form the complete set of lego blocks:

| Operation | Forward | Local Gradient |
|-----------|---------|----------------|
| a + b | a + b | ∂/∂a = 1, ∂/∂b = 1 |
| a × b | a · b | ∂/∂a = b, ∂/∂b = a |
| a^n | aⁿ | ∂/∂a = n · aⁿ⁻¹ |
| log(a) | ln(a) | ∂/∂a = 1/a |
| exp(a) | eᵃ | ∂/∂a = eᵃ |
| relu(a) | max(0,a) | ∂/∂a = 1 if a > 0, else 0 |

`backward()` walks the computation graph in reverse topological order, multiplying and accumulating gradients. The `+=` (not `=`) is critical — when a value is used in multiple places, gradients from each path must be summed (multivariable chain rule).

## Production Equivalent

PyTorch's `loss.backward()` is the same algorithm operating on tensors (arrays of scalars) instead of individual scalars, running on GPUs for parallelism. Algorithmically identical, orders of magnitude faster.

## Related

- [Transformer Architecture](concept-transformer-architecture.md) — the computation graph that autograd differentiates through
- [Training Dynamics](concept-training-dynamics.md) — how gradients are used to update parameters
- [microgpt](entity-microgpt.md) — implementation
