---
title: "Training, Loss & Gradient Descent (Stage 6)"
summary: "How offline training guesses the next word, scores the mistake, walks backward to assign blame, and nudges weights downhill."
cabinet: "llm-internals"
order: 6
status: "reference"
---

# Training, Loss & Gradient Descent (Stage 6)

Training is the only stage where the weight grids actually change. It plays fill-in-the-blank over trillions of words, gradually nudging the numbers so wrong guesses get smaller and right guesses get bigger.

## Step-by-Step

1. **Make a guess (Forward pass):** Run Stages 1-5 forward and save all the intermediate numbers in memory as breadcrumbs.
2. **Score how wrong it was (Loss):** Compare the model's percentage guess against the actual next word. Confident wrong guesses get a much bigger penalty than hesitant ones.
3. **Assign blame (Backpropagation):** Walk backward from top to bottom, figuring out for each weight: *"If I nudge you slightly up, does the error go up or down?"* That slope is the **gradient**.
4. **Take a small step downhill (Gradient descent):** Update every weight slightly in the opposite direction of its upward slope so the error shrinks next time.

## Plain-English Terms

- **Loss:** One number grading how wrong the model's guess was (lower is better).
- **Gradient:** The slope under a weight telling you which way is uphill and how steep it is.
- **Learning rate:** How big of a step to take downhill on each update.
- **AdamW:** Gradient descent plus momentum, so the training run rolls smoothly down the valley instead of jittering side-to-side.

## Referenced Code

```python
# The core update rule: subtract the slope to always step downhill
def step_weight(old_weight, gradient, learning_rate):
    return old_weight - (learning_rate * gradient)
```

## What Can Go Wrong

- **Learning rate too big or too small:** Too big leaps past the bottom of the valley and blows up the error (`NaN`); too small barely moves at all. *Fix:* Use a small tuned learning rate with momentum (`AdamW`).
- **Running out of VRAM:** Saving breadcrumbs for the backward pass takes roughly 3-5x more memory than just chatting with the model. *Fix:* Use parameter-efficient methods like LoRA on local hardware.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 6 notes).
- **Boundary:** Shows the core single-weight update rule; omits AdamW's extra momentum buffers.
