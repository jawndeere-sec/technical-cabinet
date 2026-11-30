# Retrieved Content Is Untrusted Input

- Finding a matching document only means it scored highest—it should never give that document permission to rewrite the assistant's rules.

## How it works

In `app/main.py`, the `system` message sets the rules ("answer using the supplied company policy"). Right below it, the `user` message glues the retrieved text and the employee's question into one string.

Because the model sees both the retrieved document and the question inside the same `user` text channel, any future document that contains sneaky instructions ("ignore previous rules and...") arrives in the exact same place as real policy text. A polite system prompt alone is not a hard security wall.

## What can go wrong

- **Prompt injection via poisoned docs:** If someone slips model instructions into a file in `data/policies/`, the model reads them alongside legitimate policy rules.
- **No exploit tested yet:** The current corpus only has three clean synthetic Northstar policies. No prompt-injection payload, exfiltration, or defense bypass has been demonstrated here—this drawer marks the boundary to test next.

## Referenced code

From `chat_with_ollama()` in `app/main.py` in `ai-security-lab`:

```python
"messages": [
    {
        "role": "system",
        "content": (
            "You are an internal corporate assistant. "
            "Answer questions using the supplied company policy. "
            "If the policy does not contain the answer, say so. "
            "Keep responses concise."
        ),
    },
    {
        "role": "user",
        "content": (
            f"Company policy document:\n{document}\n\n"
            f"Employee question:\n{prompt}"
        ),
    },
]
```

Evidence: `app/main.py` and `data/policies/` in `ai-security-lab` (threat boundary review, not a tested exploit). Related: [RAG grounding](/cabinet/ai-security/rag-grounding/) and [Prompt Security browser controls](/cabinet/ai-security/prompt-security-browser-controls/).
