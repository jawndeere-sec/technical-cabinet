---
title: "LLM Pipeline in a Nutshell (Overview)"
summary: "A plain-English map of how a prompt moves bottom-to-top through an LLM during chat, and where training fits in."
cabinet: "llm-internals"
order: 0
status: "reference"
---

# LLM Pipeline in a Nutshell (Overview)

An LLM is a frozen stack of number grids. It reads your prompt from bottom to top, lets words share context, checks stored patterns one word at a time, and picks the next word. Nothing inside the model learns or changes while you chat.

## The 6 Steps

```text
[Your Prompt]
  |
  v  Stage 1: Turn text into IDs and starting lists of numbers (with word order)
  |
  +-> Stage 2: Attention (words look backward and share context)
  |   Stage 3: Softmax (turn messy scores into percentages adding to 100%)
  |   Stage 4: MLP / SwiGLU (each word checks stored knowledge alone)
  +-- Repeat Stages 2-4 dozens of times going up the stack
  |
  v  Stage 5: Pick one next word at the top, add it to the prompt, and repeat

(Offline only)
  Stage 6: Training (guess -> score how wrong -> walk backward -> nudge weights)
```

## Plain-English Terms

- **Model (on disk):** Just three static files—the giant grids of learned numbers (weights), the dictionary that chops text into tokens (`tokenizer.json`), and the blueprint for how many layers it has (`config.json`).
- **Inference engine:** The app (like Ollama or `llama.cpp`) that loads the model file and runs the math.
- **Residual stream:** The shared vertical conveyor belt that carries each word's list of numbers up from the bottom layer to the top.
- **Inference vs. training:** Inference only reads the frozen numbers and goes bottom-to-top. Training unlocks the numbers and goes forward, then backward, to improve them.

## Referenced Code

```python
# What a chat loop actually does: run Stages 1-5 once per new token
def generate(prompt_tokens, model, kv_cache, max_tokens=256):
    tokens = list(prompt_tokens)
    for _ in range(max_tokens):
        scores = model.forward_readonly(tokens[-1], kv_cache)
        next_id = pick_next_token(scores)
        if next_id == model.eos_token_id:
            break
        tokens.append(next_id)
    return tokens
```

## What Can Go Wrong

- **Expecting the model to remember between chats:** Because the weights are frozen, facts you teach it in a chat only live in that session's temporary memory. Once you open a new chat, they are gone. *Fix:* Pass important facts in your prompt or via RAG every time.

## Evidence

- **Source:** Physical lab notebook *AI/ML Systems: Deep Understanding* (Pages 1-7).
- **Boundary:** Conceptual overview only—no hardware benchmarks or training runs included.
