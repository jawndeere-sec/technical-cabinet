---
title: "Prediction & Decoding (Stage 5)"
summary: "How the last word at the top scores every word in the dictionary, trims junk options, and picks one output token."
cabinet: "llm-internals"
order: 5
status: "reference"
---

# Prediction & Decoding (Stage 5)

Once the prompt reaches the very top of the stack, only the **last word** steps out to guess what comes next. This entire stage is regular runtime code picking one token—no neural network weights change here.

## Step-by-Step

1. **Score the whole dictionary:** The last word is multiplied against the Unembedding matrix to give a raw score (logit) to every word in the model's vocabulary.
2. **Apply Temperature:** Divide the raw scores by Temperature before Softmax. Lower numbers make the top guess pull further ahead; higher numbers flatten the odds for more variety. At `0`, just take the #1 winner.
3. **Block illegal tokens (for JSON / schemas):** A rule-following parser (state machine) checks what characters are legally allowed next and sets illegal tokens to negative infinity so they get a `0%` chance.
4. **Trim the noisy tail:** Run Softmax, then drop low-probability junk using `Top-K`, `Top-P`, or `Min-P`, and rescale the leftovers so they add back up to `100%`.
5. **Roll and repeat:** Pick one winning token, stream it out, append it to the prompt, and repeat until the model emits `<EOS>` (stop).

## Plain-English Terms

- **Temperature:** A knob controlling how confident or varied the picks are.
- **Renormalization:** After chopping off tail words, dividing each survivor by the new total so the percentages add back up to `100%`.
- **Logit masking:** Setting forbidden tokens to `-inf` before Softmax so they cannot be picked.

## Referenced Code

```python
# Force valid syntax by setting illegal next tokens to -inf before Softmax
def mask_illegal_tokens(logits, legal_token_ids):
    return [
        score if token_id in legal_token_ids else float("-inf")
        for token_id, score in enumerate(logits)
    ]
```

## What Can Go Wrong

- **Expecting `temperature = 0` to guarantee valid JSON:** Picking the highest-scoring token still relies on guesses and can still drop a closing brace or add a trailing comma. *Fix:* Use grammar or JSON schema logit masking.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 5 notes).
