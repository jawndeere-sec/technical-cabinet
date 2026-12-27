---
title: "Start-to-Finish Walkthrough (One Prompt)"
summary: "A single concrete prompt traced step by step from raw text to the next predicted token, plus one offline training pass."
cabinet: "llm-internals"
order: 7
status: "reference"
---

# Start-to-Finish Walkthrough (One Prompt)

Here is what happens when you type `"Check port"` and hit Enter. No jargon—just one real pass through every stage in order.

## Part 1: Answering Your Prompt (Inference — Frozen Weights)

1. **Stage 1 (Chop & Look Up):**
   - Your prompt `"Check port"` is chopped into two tokens: `"Check"` and `" port"`.
   - The tokenizer turns them into fixed integer IDs, Layer 0 looks up a starting list of numbers (vector) for each ID, and attaches a position tag so the model knows `"Check"` came before `" port"`.

2. **Stage 2 (Attention — Words Talk):**
   - `" port"` looks backward at `"Check"`. Its Query asks *"what action am I attached to?"* and matches `"Check"`'s Key.
   - `" port"` blends `"Check"`'s Value backpack into its own list of numbers so it now represents *"checking a port"* instead of just the word *"port"* floating alone.

3. **Stage 3 (Softmax — Clean Percentages):**
   - Those raw match scores get lifted above zero with `e^x` and scaled so they add up to `100%`. Nothing gets dropped, and close runner-ups stay alive.

4. **Stage 4 (MLP — Solo Knowledge Check):**
   - `" port"` steps off the conveyor belt by itself and runs through stored knowledge grids: expand into a wider workspace (`W_up`), mute weak matches with the gate (`W_gate` + switch), and compress back down (`W_down`).
   - Stages 2, 3, and 4 repeat dozens of times going up the stack as the vector gets sharper and more specific.

5. **Stage 5 (Pick the Next Word):**
   - At the very top, only the last token (`" port"`) exits to score the entire vocabulary.
   - Temperature rescales the gaps, optional rules (like JSON schema logit masking) set illegal tokens to `-inf` (`0%`), Softmax turns scores into percentages, tail filters trim weird words and rescale survivors to `100%`, and one token—say `" 22"`—is picked.
   - `" 22"` is streamed to your screen, added to the prompt, and the loop runs again using the saved KV cache until the model outputs `<EOS>` (stop).

## Part 2: How It Learned `" 22"` in the First Place (Stage 6 — Offline Only)

1. **Guess:** During training, the model reads `"Check port"` with the real answer `" 22"` hidden, runs Stages 1-5 forward, and saves intermediate numbers in memory.
2. **Score the mistake:** If the model only gave `" 22"` a `20%` chance, Loss gives it a steep penalty.
3. **Walk backward:** Backpropagation marches top to bottom, tagging every weight with its slope (gradient) to show which direction shrinks the error.
4. **Nudge the weights:** Gradient descent updates every weight slightly downhill: `new_weight = old_weight - (learning_rate * gradient)`.

## Referenced Code

```python
# Complete conceptual trace for one generated token + one offline update
def inference_step(prompt_tokens, model, kv_cache):
    stream = model.embed(prompt_tokens)
    stream = model.run_layers_readonly(stream, kv_cache)
    logits = model.unembed(stream[-1])
    return model.sample(logits)

def training_step(old_weight, gradient, learning_rate):
    return old_weight - (learning_rate * gradient)
```

## What Can Go Wrong

- **Expecting the model to learn from Part 1:** Part 1 never runs Stage 6. Telling the model `"our port changed to 2222"` only lives in the current chat's KV cache and disappears in a new chat. *Fix:* Pass current facts in your prompt or via RAG every time.

## Evidence

- **Source:** Physical lab notebook *AI/ML Systems: Deep Understanding* (Pages 1-7).
- **Boundary:** Conceptual trace only; real models batch tokens and run multi-head attention in parallel on GPU.
