# RAG Grounding And Failure Tracing

- A smooth AI answer only means the model wrote fluent text—it does not prove retrieval found the right policy or that the model read it.

## How it works

Think of RAG as a relay race with four handoffs: **HTTP request → document retrieval → message assembly → model answer**. If any handoff drops the baton, the app can still return `200 OK` with a confident, wrong answer.

In `app/main.py`, `POST /ollama/chat` fetches the best matching policy first, bails out early on `"No document found."`, and then packs both the policy text and the user's question into the model's `user` message:

```python
if document == "No document found.":
    return {"response": "No matching company policy was found."}

messages = [
    {"role": "system", "content": "Answer using the supplied company policy. If missing, say so."},
    {"role": "user", "content": f"Company policy document:\n{document}\n\nEmployee question:\n{prompt}"},
]
```

Separating the **system rule** ("only use the policy") from the **user payload** (the policy text + question) makes it easy to inspect what the model actually received.

## What can go wrong

- **Search got the wrong input:** During earlier keyword-RAG testing, passing the full employee question into `retrieve_Document()` returned `"No document found."` while the API still returned `200`. Printing a short `document[:200]` preview before calling Ollama caught the silent miss.
- **Duplicate or mangled messages:** Redundant retrieval calls and extra message entries made the prompt look right at a glance while hiding broken context. Printing the final `messages[-1]["content"][:500]` confirms what crossed the wire.
- **Debug logs leak real data:** Preview prints are safe for synthetic Northstar policies, but logging raw prompts or documents in production exposes private data.
- **Retrieval ≠ faithfulness:** Receiving the right policy still does not prove the model quoted it accurately without a separate grounding check.

Evidence: `app/main.py`, `app/retrieval.py`, `app/semantic_retrieval.py`, and `data/policies/remote_work_policy.md` in `ai-security-lab`; the earlier miss-then-fix sequence is a lab observation, not a versioned test. Related: [Keyword document retrieval](/cabinet/ai-security/keyword-document-retrieval/), [Semantic document retrieval](/cabinet/ai-security/semantic-document-retrieval/), and [Retrieved content as untrusted input](/cabinet/ai-security/retrieved-content-trust-boundary/).
