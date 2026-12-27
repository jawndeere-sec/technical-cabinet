---
title: "Normalization & Softmax (Stage 3)"
summary: "How messy raw scores get turned into clean positive percentages that add up to 100%."
cabinet: "llm-internals"
order: 3
status: "reference"
---

# Normalization & Softmax (Stage 3)

Raw match scores coming out of the model can be negative, zero, or huge. Softmax cleans them up into positive percentages that add up to 100%—letting strong matches stand out without throwing away runner-ups.

## Step-by-Step

1. **Start with raw scores (logits):** For example, `[-2, 0, 3]`. You cannot divide these directly by their sum because negatives break the percentages.
2. **Lift everything above zero:** Raise Euler's number (`e`, about `2.718`) to the power of each score. Even negative numbers become tiny positive numbers, and bigger scores pull further ahead.
3. **Divide by the new total:** Divide each positive number by the sum of all of them so the final list adds up to `1.0` (`100%`).

## Plain-English Terms

- **Logits:** Unfiltered raw scores before they are turned into percentages.
- **Normalization:** Scaling a messy list of numbers onto a clean range so they are easy to compare (here, `0%` to `100%` summing to `100%`).
- **Why Softmax instead of max:** Picking only the #1 winner (`100%`) kills all runner-ups. Softmax keeps the door slightly open for close second-place options.

## Referenced Code

```python
import math

def softmax(logits):
    # Subtract the max first so huge numbers do not overflow
    top = max(logits)
    exps = [math.exp(score - top) for score in logits]
    total = sum(exps)
    return [e / total for e in exps]
```

## What Can Go Wrong

- **Dividing raw scores by their sum:** If any score is negative, you get negative "probabilities" or numbers over 100%. *Fix:* Exponentiate before dividing.
- **Huge positive numbers overflowing:** Calling `math.exp(1000)` crashes in Python. *Fix:* Subtract `max(logits)` first—the final percentages come out identical.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 3 notes).
- **Boundary:** Shows the standard calculation; omits GPU-level fused kernel optimizations.
