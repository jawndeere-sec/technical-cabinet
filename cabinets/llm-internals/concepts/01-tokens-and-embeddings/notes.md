---
title: "Tokens & Embeddings (Layer 0)"
summary: "How raw text is chopped into fixed integer IDs and mapped to starting vectors plus a position signal."
cabinet: "llm-internals"
order: 1
status: "reference"
---

## The ELI5

Before any math happens, raw text is chopped into fixed integer IDs and mapped to starting lists of numbers (vectors) plus a position signal so word order is preserved. This covers LLM input encoding at Layer 0, not standalone RAG embedding models.

## Key Terms

- **Tokenizer (`tokenizer.json`):** The dictionary and merge rules that chop raw text into subword chunks (**tokens**) and assign each chunk a fixed integer ID.
- **Vector / Embedding:** A list of numbers representing a token's starting meaning in concept space.
- **Built-in Embedding Table ($W_E$):** The lookup table inside Layer 0 of the LLM that maps each Token ID to its starting vector. *(External models like `nomic-embed-text` are separate standalone encoders for RAG search, not used inside `qwen3:14b`.)*
- **Positional Signal:** A sequence encoding added to each token vector so the model distinguishes word order (e.g., `"Check port 22"` vs. `"22 port Check"`).

## How It Works

1. The tokenizer splits your prompt into subword chunks and converts each chunk into its exact integer ID.
2. Layer 0 looks up each ID's row inside $W_E$ to pull its starting vector onto the bottom of the Residual Stream.
3. The positional signal attaches order information so Attention layers know which tokens came earlier or later.

## Referenced Code

```python
# Minimal conceptual lookup at Layer 0
def embed_tokens(token_ids: list[int], W_E: list[list[float]], pos_vectors: list[list[float]]):
    stream = []
    for pos, tid in enumerate(token_ids):
        base_vec = W_E[tid]
        pos_vec = pos_vectors[pos]
        stream.append([b + p for b, p in zip(base_vec, pos_vec)])
    return stream
```

## What Can Go Wrong

- **Mismatched tokenizer and weights:** Running weights without their exact `tokenizer.json` looks up the wrong rows in $W_E$ and produces gibberish. *Guardrail:* Bundle weights, tokenizer, and `config.json` together (e.g., inside a `.gguf` file).

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 1 notes).
- **Boundary:** Conceptual lookup pattern only; omits RoPE rotary math details used in modern decoders.
