# Basic Structure And Imports

- Python runs files top-to-bottom—use `if __name__ == "__main__":` so importing a helper doesn't accidentally run the script's main code, and run tools with `python -m` so Python sees your project root.

## How it works

A `.py` file is both a runnable script and an importable module. Wrapping your entry point in `if __name__ == "__main__":` tells Python: *"only run `main()` when I execute this file directly, not when another file imports from it."*

```python
def greet(name: str) -> str:
    return f"Hello, {name}"

if __name__ == "__main__":
    print(greet("Matt"))
```

Always run tools from inside your virtual environment using `python -m` (for example, `.venv/bin/python -m pytest`). That puts the current directory on `sys.path` so imports like `from app.semantic_retrieval import cosine_similarity` work without `PYTHONPATH` hacks.

## What can go wrong

- **`ModuleNotFoundError: No module named 'app'`:** Running `.venv/bin/pytest` directly failed in `ai-security-lab` because the script wrapper didn't add the repo root to `sys.path`. Switching to `.venv/bin/python -m pytest` fixed it immediately.
- **Side effects on import:** Code sitting at the top level outside `if __name__ == "__main__":` executes the moment another file imports that module.

## Referenced code

From `tests/test_semantic_retrieval.py` in `ai-security-lab` (run with `.venv/bin/python -m pytest`):

```python
import pytest
from app.semantic_retrieval import cosine_similarity
from app.semantic_retrieval import retrieve_semantic
```

Evidence: Python 3 documentation (`__main__` and `sys.path`) plus the observed `ModuleNotFoundError` → `python -m pytest` fix in `ai-security-lab`. Related: [`pytest` unit and integration tests](../pytest-unit-and-integration/notes.md).
