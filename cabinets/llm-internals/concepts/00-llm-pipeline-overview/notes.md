---
title: "LLM Pipeline in a Nutshell (Overview)"
summary: "How a prompt moves bottom-to-top through a frozen stack of number grids during inference, plus where offline training fits in."
cabinet: "llm-internals"
order: 0
status: "reference"
---

## The ELI5

An LLM is a frozen stack of number grids that reads your prompt bottom-to-top, lets words share context, checks stored patterns solo, and rolls a filtered weighted die to pick the next word. This drawer maps the full pipeline conceptually; it does not cover specific model benchmarks or hardware throughput.

## Key Terms

- **Model (On Disk):** The static bundle of three files: **learned weight matrices** (~99.9% of the file size), **tokenizer rules** (`tokenizer.json`), and the **layer-shape blueprint** (`config.json`).
- **Inference Engine:** Runtime software (like Ollama, `llama.cpp`, or vLLM) that loads the model file and executes matrix math, Softmax, sampling, and the KV cache.
- **Residual Stream:** The central vertical bus of numbers that a prompt's vectors ride up from Layer 0 to the top exit. Attention and MLP blocks read from it and add their updates back onto it.
- **Inference vs. Training:** **Inference** is a read-only forward pass (bottom to top) with frozen weights. **Training** is a round trip (forward -> loss -> backward) that updates weights offline.
- **Open-Weight Model:** A model whose trained parameter matrices are downloadable for local execution, even if its training dataset and code stay private.

## How It Works

```text
[Text]
  |
  v  1. Tokens & Embeddings (Layer 0: text -> IDs -> vectors + position)
  |
  +-> 2. Attention (cross-token routing: Q, K, V)
  |   3. Normalization & Softmax (raw scores -> % summing to 100%)
  |   4. MLP / SwiGLU (solo per-token knowledge lookup & gate)
  +-- (Repeated N layers tall -- weights stay frozen during inference)
  |
  v  5. Prediction & Decoding (W_U -> Temperature -> Softmax -> Filter -> Sample)
[Next Token] --> appended to prompt & looped via KV Cache until <EOS>

(Offline only) 6. Training: Loss -> Backprop (top -> bottom) -> Gradient Descent
```

- **Stateless between requests:** During inference, the model resets to the same frozen weights on every new API call.
- **Two hardware phases:** **Prefill** processes your entire prompt in parallel to populate the KV cache (usually compute-bound). **Decode** generates one token at a time while reading weights and cached vectors from memory (usually memory-bandwidth-bound).

## Referenced Code

```python
# Conceptual forward loop during inference (frozen weights, no gradients)
def generate(prompt_tokens, model, kv_cache, max_tokens=256):
    tokens = list(prompt_tokens)
    for _ in range(max_tokens):
        logits = model.forward_readonly(tokens[-1], kv_cache)  # Stages 1-5
        next_id = sample_next_token(logits)
        if next_id == model.eos_token_id:
            break
        tokens.append(next_id)
    return tokens
```

## What Can Go Wrong

- **Treating inference like it learns:** New facts told to the model in chat only live in the temporary session context and vanish in a fresh chat. *Guardrail:* Inject persistent facts via RAG or system prompts on every call.

## Evidence

- **Source:** Physical lab notebook *AI/ML Systems: Deep Understanding* (Pages 1-7).
- **Boundary:** Conceptual architecture map only--no PyTorch training runs or local throughput benchmarks attached.
