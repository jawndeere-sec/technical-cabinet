---
title: "Prediction & Decoding (The Exit)"
summary: "How the last token exits through Unembedding, Temperature, tail filters, and state-machine logit masking."
cabinet: "llm-internals"
order: 5
status: "reference"
---

## The ELI5

Only the **last token** exits the top of the stack to score the entire vocabulary, trim weird long-tail words, and draw one next token using deterministic C++ runtime code--no neural network weights are modified here.

## Key Terms

- **Unembedding Matrix ($W_U$):** The exit table flipped sideways from Layer 0; multiplies the final token vector against all ~150k vocabulary words to produce raw logits. *(Often weight-tied with $W_E$ in smaller models to save memory.)*
- **Temperature ($T$):** A confidence dial that divides raw logits (`logit / T`) *before* Softmax. Low $T$ (`0.1-0.3`) stretches gaps for predictable output; high $T$ (`1.2-2.0`) flattens odds for variety; `T = 0` skips sampling and picks #1 (**greedy decoding**).
- **Top-K / Top-P / Min-P:** Tail-trimming filters run *after* Softmax. **Top-K** keeps a fixed count of top words. **Top-P (Nucleus)** keeps the smallest group summing to $P$ (e.g., `90%`). **Min-P** drops any word weaker than a fraction of the #1 leader.
- **Renormalization:** Rescaling surviving candidate probabilities after trimming the tail so they add back up to `1.0` (`token_prob / sum_of_survivors`).
- **State Machine Parser (FSM):** A deterministic rulebook that occupies one named syntax mode (state) at a time and defines the exact legal next tokens (**logit masking**).
- **`<EOS>` (End of Sequence):** A special stop token inside the vocabulary that tells the loop to halt generation.

## How It Works

1. Only Token #`N` (the last position) enters $W_U$ to produce raw logits across the vocabulary.
2. Optional repetition penalties subtract points from recently used words, then logits are divided by Temperature ($T$).
3. **Structured Outputs (Logit Masking):** Before Softmax, a state machine parser (e.g., GBNF / JSON Schema) overwrites every syntax-breaking token's logit with $-\infty$ so $e^{-\infty} = 0$ (`0%` chance).
4. Softmax converts logits to percentages, truncation filters chop the noisy tail and renormalize, and a seeded PRNG draws **1 winning Token ID**--appending it back into Layer 0 via the KV cache until `<EOS>`.

## Referenced Code

```python
# State machine syntax guardrail before Softmax (Stage 5)
def mask_illegal_tokens(logits: list[float], legal_ids: set[int]) -> list[float]:
    return [
        score if token_id in legal_ids else float("-inf")
        for token_id, score in enumerate(logits)
    ]
```

## What Can Go Wrong

- **Relying on `temperature = 0` for valid JSON:** Greedy decoding still predicts syntax by probability and can emit trailing commas or unclosed braces. *Guardrail:* Enforce a grammar or JSON schema with logit masking.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 5 notes).
