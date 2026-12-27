---
title: "Normalization & Softmax"
summary: "Why raw logits need exponentiation before scaling into positive probability distributions summing to 1.0."
cabinet: "llm-internals"
order: 3
status: "reference"
---

# Normalization & Softmax
## The ELI5

Softmax turns messy, unbounded raw scores (**logits**) into clean positive percentages that add up to 100% without throwing away runner-up candidates. It runs in two places: inside every Attention head and at the top exit of the model.

## Key Terms

- **Logits:** Raw, uncalibrated compatibility scores straight out of a dot product or the Unembedding Matrix. They have no upper or lower bound (positive, zero, or negative).
- **Normalization:** Scaling a messy list of numbers onto a clean standard range--here, a **probability distribution** where every value sits between `0.0` and `1.0` and all values sum to `1.0`.
- **Euler's Number ($e \approx 2.718$):** A math constant used in $e^x$ because (1) $e^x$ is strictly positive even for large negative numbers, and (2) in calculus, the slope of $e^x$ is itself, making training gradients faster and cleaner.
- **Hard `max` / `argmax`:** Picking only the single highest score (`100%`) and setting every other candidate to `0%`. Softmax is "soft" because it lets the leader dominate while keeping runner-ups alive.

## How It Works

1. **Exponentiate ($e^x$):** Lifts every raw logit above zero and stretches gaps so stronger matches pull further ahead.
2. **Divide by the new sum:** Normalizes every exponentiated score so the entire list sums to `1.0`.

## Referenced Code

```python
import math

def softmax(logits: list[float]) -> list[float]:
    exps = [math.exp(z) for z in logits]
    total = sum(exps)
    return [e / total for e in exps]
```

## What Can Go Wrong

- **Naive division fails on negatives:** Dividing raw logits by their sum yields negative probabilities or values over 100%. *Guardrail:* Exponentiate ($e^x$) before dividing by the sum.
- **Floating-point overflow:** Large positive logits (e.g., `1000`) overflow `math.exp`. *Guardrail:* In production code, subtract `max(logits)` from every logit before exponentiating (mathematically identical output).

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 3 notes).
