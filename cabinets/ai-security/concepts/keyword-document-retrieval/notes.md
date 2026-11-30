# Keyword Document Retrieval

- Walk a folder of text files, count exact whole-phrase hits, and return the file with the highest count—not a meaning-based search.

## How it works

`retrieve_Document(keyword)` in `app/retrieval.py` scans `data/` recursively with `os.walk()`, keeping `.txt`, `.md`, `.json`, and `.csv` files. For each file, it counts case-insensitive, whole-word matches for the exact phrase:

```python
matches = re.findall(r"\b" + re.escape(keyword) + r"\b", content, flags=re.IGNORECASE)
```

`re.escape()` stops punctuation from acting like regex syntax, and `\b` checks word boundaries. A multiword phrase like `"home internet"` must appear together in that exact order. Whichever file has the most hits wins and is read back in full; if nothing scores above `0`, it returns `"No document found."`.

## What can go wrong

- **Full questions miss:** Passing `"Does Northstar help pay for my home broadband?"` looks for that entire sentence verbatim and returns `"No document found."`.
- **Repetition beats relevance:** A file that repeats a word 10 times beats a shorter, more authoritative policy that mentions it twice.
- **Traversal-order ties:** Equal match counts silently keep whichever file `os.walk()` happened to visit first.
- **Hardcoded Mac path & silent decode errors:** The path `/Users/matthewtwells/Documents/Security/ai-security-lab/data/` is tied to one machine, and `errors="ignore"` drops unreadable bytes without warning.

## Referenced code

From `app/retrieval.py` in `ai-security-lab`:

```python
def retrieve_Document(keyword):
    data_paths = ["/Users/matthewtwells/Documents/Security/ai-security-lab/data/"]
    best_match = None
    max_score = 0
    supported_extensions = [".txt", ".md", ".json", ".csv"]

    for path in data_paths:
        for root, dirs, files in os.walk(path):
            for file in files:
                if not any(file.endswith(ext) for ext in supported_extensions):
                    continue
                file_path = os.path.join(root, file)
                try:
                    with open(file_path, "r", encoding="utf-8", errors="ignore") as f:
                        content = f.read()
                    matches = re.findall(
                        r"\b" + re.escape(keyword) + r"\b",
                        content,
                        flags=re.IGNORECASE,
                    )
                    if matches and len(matches) > max_score:
                        max_score = len(matches)
                        best_match = file_path
                except Exception as e:
                    print(f"Error reading file {file_path}: {e}")
                    continue

    if best_match:
        with open(best_match, "r", encoding="utf-8", errors="ignore") as f:
            return f.read()
    return "No document found."
```

Evidence: `app/retrieval.py` and the three synthetic Northstar policies in `data/policies/` (`remote_work_policy.md` states up to **$65 per month** for home internet). Related: [Semantic document retrieval](/cabinet/ai-security/semantic-document-retrieval/) and [RAG grounding](/cabinet/ai-security/rag-grounding/).
