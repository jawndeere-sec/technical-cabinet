---
title: "Training, Loss & Gradient Descent (Offline Only)"
summary: "How offline training scores mistakes with Cross-Entropy Loss, runs backpropagation, and nudges weights downhill."
cabinet: "llm-internals"
order: 6
status: "reference"
---

## The ELI5

Training unlocks the weights and plays massive fill-in-the-blank: guess the next word, score how wrong the guess was, march backward to assign blame, and nudge every weight slightly downhill toward lower error.

## Key Terms

- **Cross-Entropy Loss:** The error score grading the Softmax probability given to the true next token--uses a negative-log curve so **confident mistakes** get punished harder than hesitant guesses.
- **Backpropagation:** The top-to-bottom blame-assignment pass using the calculus chain rule to calculate every weight's **gradient** (slope).
- **Gradient (Slope):** Tells each weight two things: which direction goes *uphill* toward higher error, and how steep that hill is.
- **Gradient Descent:** The update rule that steps in the *opposite* direction of the gradient (`new_weight = old_weight - learning_rate * gradient`) to reduce error.
- **Learning Rate:** The step-size multiplier controlling how big a nudge each weight takes downhill.
- **Batch Size:** The number of tokens whose gradients are averaged together before taking one smooth weight update.
- **AdamW:** The standard LLM optimizer--Gradient Descent plus **momentum** (remembering the general downhill direction so updates don't jitter side-to-side).

## How It Works

1. **Forward Pass + Breadcrumbs:** Runs Stages 1-5 forward to Softmax and saves intermediate activations in VRAM for the backward pass.
2. **Loss Calculation:** Compares the Softmax probability table against the actual next word to compute Cross-Entropy Loss.
3. **Backpropagation:** Walks top-to-bottom across all layers, computing a gradient for every weight (reusing $e^x$ values from the forward pass).
4. **Optimizer Step (`AdamW`):** Nudges every weight downhill in parallel.

## Referenced Code

```python
# Core Gradient Descent update rule -- subtracting the gradient steps downhill
def step_weight(old_weight: float, gradient: float, learning_rate: float) -> float:
    return old_weight - (learning_rate * gradient)
```

## What Can Go Wrong

- **Learning rate too high / too low:** Too high overshoots the error valley until loss explodes (`NaN`); too low stalls progress. *Guardrail:* Tune step size and use warmup/decay with `AdamW`.
- **Training VRAM wall:** Saving activations for backpropagation plus optimizer state typically takes roughly 3-5x more memory than inference. *Guardrail:* Use LoRA or parameter-efficient fine-tuning instead of full-weight updates on local hardware.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 6 notes).
- **Boundary:** Single-weight conceptual update rule; omits AdamW's running first/second moment buffers.
