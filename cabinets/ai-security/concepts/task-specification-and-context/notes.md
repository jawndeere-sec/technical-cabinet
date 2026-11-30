# Task Specification And Context Budgets

- Better AI answers usually come from giving clearer instructions and tighter context—not from hoping the model got smarter.

## How it works

Treat a prompt like a five-part work order you can hand to a teammate:

```text
Role:        Who is doing the work
Context:     The source files or facts to use
Task:        The exact action verb (summarize, compare, extract)
Constraints: What to leave out or never guess
Format:      The shape of the output (table, bullets, JSON)
```

When an output feels generic, check **Context**; when it does the wrong thing, check **Task**; when it wanders out of bounds, check **Constraints**. For big tasks, split the work into small stages with clear outputs instead of stuffing everything into one giant prompt.

## What can go wrong

- **Compaction drops early rules:** Long conversations summarize older messages, so key constraints at the top can fade unless you keep them in a persistent file or re-check the primary source.
- **Skills aren't deterministic:** A reusable Skill keeps a workflow consistent, but the model can still slip and needs verification.
- **Context window ≠ system RAM:** Adding more RAM to a local Mac does not expand a local model's context window—if memory + tool instructions fill the window, the task fails before it starts.

Evidence: Apple Notes (*Claude Certified Associate - Module 1* and *Module 2*) plus a local context-limit observation. Study notes only—not a lab code test or a claim of completed Anthropic certification. Related: [RAG grounding](/cabinet/ai-security/rag-grounding/) and [Verifying AI output against evidence](/cabinet/ai-security/ai-output-verification/).
