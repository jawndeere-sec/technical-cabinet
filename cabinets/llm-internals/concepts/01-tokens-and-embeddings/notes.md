---
title: "Tokens & Embeddings (Stage 1)"
summary: "How raw text gets chopped into number IDs, turned into starting lists of numbers, and tagged with word order."
cabinet: "llm-internals"
order: 1
status: "reference"
---

# Tokens & Embeddings (Stage 1)

Computers cannot do math on letters. Stage 1 chops your text into chunks, gives each chunk an ID number, looks up a starting list of numbers for it, and tags where it sits in the sentence.

## Step-by-Step

1. **Chop the text into tokens:** The tokenizer splits your prompt into common words or word pieces (for example, `"port"` or `"ing"`) and assigns each piece a fixed ID number.
2. **Look up a starting vector:** The model opens a built-in table at Layer 0 and grabs the row of numbers assigned to that ID. Those numbers are the model's starting representation of the word's meaning.
3. **Add word order:** Because a list of words alone loses sequence, the model adds a position signal so `"Check port 22"` is different from `"22 port Check"`.

## Plain-English Terms

- **Token:** A word or piece of a word that the model reads as one unit.
- **Embedding (vector):** Just a list of numbers representing what a token means.
- **Built-in embedding table:** The lookup table baked into Layer 0 of the LLM. This is separate from external RAG embedding models like `nomic-embed-text`.
- **Position signal:** Extra math that tells later layers where each token appeared in the sentence.

## Referenced Code

```python
# Look up each token's starting list of numbers and add its position
def embed_tokens(token_ids, embedding_table, position_vectors):
    stream = []
    for pos, tid in enumerate(token_ids):
        word_vec = embedding_table[tid]
        pos_vec = position_vectors[pos]
        stream.append([w + p for w, p in zip(word_vec, pos_vec)])
    return stream
```

## What Can Go Wrong

- **Wrong tokenizer for the model:** If you pair a model's weights with the wrong `tokenizer.json`, every word ID points to the wrong row in the table and outputs nonsense. *Fix:* Keep weights, tokenizer, and config bundled together (like in a `.gguf` file).

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 1 notes).
- **Boundary:** Covers the plain-English lookup concept; skips rotary position math (RoPE).
