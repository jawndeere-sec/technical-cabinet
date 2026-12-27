---
title: "Attention (Stage 2)"
summary: "How the current word looks backward at earlier words, scores which ones matter, and blends their context."
cabinet: "llm-internals"
order: 2
status: "reference"
---

# Attention (Stage 2)

Stage 2 is the only place in the model where words talk to each other. The current word looks backward at earlier words, figures out which ones are relevant, and mixes their meaning into its own list of numbers.

## Step-by-Step

1. **Give earlier words a label and a backpack:** Every earlier word stores a **Key** (what it is about) and a **Value** (the meaning it carries).
2. **Send a question backward:** The current word creates a **Query** (what it is looking for right now).
3. **Score the matches:** The model compares the Query to each earlier Key by multiplying matching slots and adding them up (a **dot product**). Higher score means a better match.
4. **Blend the backpacks:** Those scores are turned into percentages adding to 100% (Stage 3), and the model mixes the earlier Value backpacks together using those percentages.

## Plain-English Terms

- **Query / Key / Value:** What the current word is *looking for* (Query), the *label* each earlier word advertises (Key), and the *content* it hands over if matched (Value).
- **Causal mask:** The rule that stops a word from peeking ahead at future words—it can only look backward.
- **KV cache:** A temporary scratchpad in RAM that saves earlier Keys and Values so the model does not have to re-read your whole prompt every time it generates one new word.

## Referenced Code

```python
# Compare the current Query against every saved Key
def dot(a, b):
    return sum(x * y for x, y in zip(a, b))

def attention_scores(query, cached_keys):
    return [dot(query, k) for k in cached_keys]
```

## What Can Go Wrong

- **Running out of memory on long chats:** The KV cache grows steadily as your conversation gets longer, competing with the model weights for RAM. *Fix:* Cap the context window (`num_ctx`) to what you actually need.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 2 notes).
- **Boundary:** Single-head intuition only; real models run many attention heads in parallel.
