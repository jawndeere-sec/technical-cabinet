# Local Ollama Chat Over HTTP

- FastAPI and Ollama are two separate programs: FastAPI builds the JSON request, Ollama runs the model, and FastAPI parses the reply.

## How it works

Calling a local model is just an HTTP `POST` to `http://localhost:11434/api/chat`. You send a dictionary with the model name (`qwen3:14b`), `stream: False` (give me the whole answer at once), `think: False` (skip visible reasoning), and a `messages` list.

The `messages` list has two roles:
- **`system`:** Sets the rules ("you are an internal corporate IT assistant").
- **`user`:** Holds the actual question (or retrieved policy + question).

`requests.post()` returns an HTTP `Response` object, not a Python dictionary. Calling `response.json()` turns that HTTP body into a dictionary so you can read `result["message"]["content"]`.

## What can go wrong

- **No status check in the FastAPI route:** `app/ollama_client.py` calls `response.raise_for_status()` so bad HTTP codes fail loudly, but `POST /ollama/chat` in `app/main.py` does not—nor does it set a timeout.
- **Missing keys crash the route:** If Ollama returns an error JSON without `"message"`, indexing `result["message"]["content"]` raises a `KeyError` instead of a clean error message.
- **No chat memory:** Neither script stores conversation history; every request starts fresh.

## Referenced code

From `app/ollama_client.py` in `ai-security-lab`:

```python
import requests

url = "http://localhost:11434/api/chat"
headers = {"Content-Type": "application/json"}
data = {
    "model": "qwen3:14b",
    "think": False,
    "stream": False,
    "messages": [
        {
            "role": "system",
            "content": "You are an internal corporate IT assistant. Reply concisely but naturally.",
        },
        {
            "role": "user",
            "content": "Explain in clear English how a RAG application works.",
        },
    ],
}

response = requests.post(url, headers=headers, json=data)
response.raise_for_status()
result = response.json()
print(result["message"]["content"])
```

Evidence: `app/ollama_client.py` and `app/main.py` in `ai-security-lab`. GPU execution and the model's answer were observed during the lab, not asserted by the source files alone. Related: [FastAPI request boundaries](/cabinet/ai-security/fastapi-request-boundaries/) and [RAG grounding](/cabinet/ai-security/rag-grounding/).
