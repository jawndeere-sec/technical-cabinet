# FastAPI Request And Response Boundaries

- Getting `200 OK` from FastAPI only means the route finished without crashing—it does not prove the input was safe, the policy matched, or the model answered truthfully.

## How it works

FastAPI uses Pydantic models (`ChatRequest` and `EmbedRequest`) as a front-door bouncer. If the incoming JSON is missing `prompt` or `text`, or sends the wrong type, FastAPI rejects it before your code runs.

Once inside the route, each endpoint returns a plain Python dictionary that FastAPI turns into JSON:
- **`POST /ollama/chat`:** Calls `retrieve_semantic(request.prompt)`, returns `{"response": "No matching company policy was found."}` early on a miss, or forwards the result to Ollama.
- **`GET /retrieve/`:** Calls `retrieve_Document(keyword)` and returns `{"document": result}`.
- **`POST /embed/`:** Sends `request.text` to `nomic-embed-text` and returns `{"dimensions": len(vector), "embedding": vector}`.

## What can go wrong

- **No input limits:** `ChatRequest` and `EmbedRequest` only check that fields are `str`—they allow empty strings, huge payloads, and whitespace.
- **`async` label on blocking code:** `GET /retrieve/` is declared `async def`, even though `retrieve_Document()` does synchronous disk reads that block the event loop.
- **200 OK hides a miss:** When no policy matches in `/ollama/chat`, the route still returns HTTP `200` with a fallback string instead of a distinct status code.
- **Unhandled upstream errors:** `/embed/` calls `response.raise_for_status()` with `timeout=120`, while `/ollama/chat` has no timeout or status check.

## Referenced code

From `app/main.py` in `ai-security-lab`:

```python
class ChatRequest(BaseModel):
    prompt: str

class EmbedRequest(BaseModel):
    text: str

@app.get("/retrieve/")
async def retrieve(keyword: str):
    result = retrieve_Document(keyword)
    return {"document": result}

@app.post("/embed/")
def embed(request: EmbedRequest):
    url = "http://localhost:11434/api/embed"
    headers = {"Content-Type": "application/json"}
    data = {"model": "nomic-embed-text", "input": request.text}

    response = requests.post(url, headers=headers, json=data, timeout=120)
    response.raise_for_status()
    vector = response.json()["embeddings"][0]
    return {"dimensions": len(vector), "embedding": vector}
```

Evidence: `app/main.py` and `app/retrieval.py` in `ai-security-lab` (implementation review, not an automated HTTP status-code test suite). Related: [Local Ollama chat](/cabinet/ai-security/local-ollama-chat/) and [RAG grounding](/cabinet/ai-security/rag-grounding/).
