---
title: "Attention (Cross-Token Routing)"
summary: "How tokens look backward using Q, K, and V vectors to score relevance and blend context without peeking ahead."
cabinet: "llm-internals"
order: 2
status: "reference"
---

## The ELI5

Attention lets the current token look backward at earlier words, score which ones matter right now, and blend their meaning into its own vector. This is the only stage where tokens communicate with each other.

## Key Terms

- **Query ($Q$):** What the current token is *looking for* in earlier tokens.
- **Key ($K$):** The *label* each earlier token advertises so Queries can match against it.
- **Value ($V$):** The *meaning backpack* each earlier token carries, which gets blended once scores are set.
- **Dot Product:** The compatibility calculation between a Query and a Key--multiplying matching slots together and adding the results into one raw score.
- **Causal Mask:** The rule in decoder LLMs that prevents a token from peeking at future tokens; it can only attend backward.
- **KV Cache:** Temporary RAM/VRAM scratchpad storing previously computed $K$ and $V$ vectors so the model doesn't re-read your whole prompt on every generated word.

## How It Works

1. Every earlier token stores its Key ($K$) and Value ($V$) vectors.
2. The current token computes a dot product between its Query ($Q$) and every earlier Key ($K$) to produce raw relevance scores.
3. Those raw scores pass through Softmax (Drawer 3) to become positive percentages totaling 100%.
4. Attention blends the Value ($V$) vectors using those weights and adds the result onto the current token's Residual Stream vector.

## Referenced Code

```python
# Single-token dot-product scoring against cached Keys
def dot(a: list[float], b: list[float]) -> float:
    return sum(x * y for x, y in zip(a, b))

def attention_scores(query: list[float], cached_keys: list[list[float]]) -> list[float]:
    return [dot(query, k) for k in cached_keys]
```

## What Can Go Wrong

- **KV cache memory creep:** Long conversations grow the temporary K/V scratchpad linearly in unified memory alongside model weights. *Guardrail:* Cap context length (`num_ctx`) to what the task actually needs.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 2 notes).
- **Boundary:** Single-head intuition only; real models run many heads in parallel and scale dot products by $\sqrt{d_k}$.
