# Python Cabinet

Plain-English Python reference notes, everyday syntax patterns, and working snippets from local projects (`ai-security-lab`, `resumeengine`) plus core Python 3 / *Automate the Boring Stuff*-style building blocks.

| Drawer | Reusable question | Evidence |
| --- | --- | --- |
| [Basic structure and imports](concepts/basic-structure-and-imports/notes.md) | How do `.py` files, `__main__`, `.venv`, and module imports fit together? | Python 3 docs; `ai-security-lab` (`-m pytest` fix) |
| [Syntax and data structures](concepts/syntax-and-data-structures/notes.md) | What are the everyday list, dict, f-string, and loop patterns? | Python 3 docs; Automate the Boring Stuff patterns |
| [Files and paths with `pathlib`](concepts/files-and-paths/notes.md) | How do I read, write, and glob files cleanly without brittle string paths? | `ai-security-lab` (`semantic_retrieval.py`, `retrieval.py`) |
| [HTTP requests and JSON](concepts/http-requests-and-json/notes.md) | How do I call an API safely with `requests`, timeouts, and `raise_for_status()`? | `ai-security-lab` (`ollama_client.py`, `main.py`) |
| [`pytest` unit and integration tests](concepts/pytest-unit-and-integration/notes.md) | How do I separate fast math/logic unit tests from live-server integration tests? | `ai-security-lab` (`test_semantic_retrieval.py`) |
