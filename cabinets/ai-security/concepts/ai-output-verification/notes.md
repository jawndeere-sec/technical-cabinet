# Verifying AI Output Against Evidence

- A polished draft is just a candidate—check both whether its claims are true and whether anything important is missing before you trust it.

## How it works

Run every important AI output through two separate gates before using it:

```text
1. Accuracy:     Is every number, date, quote, and citation backed by a real source?
2. Completeness: Did the answer skip a requirement or trade-off that changes the decision?
```

Ask the model to leave missing facts blank and point to where each claim came from. Then open the cited source yourself—a model-supplied citation is a lead to check, not proof. For math or data work, run real code to compute the numbers, then inspect both the code and its inputs.

## What can go wrong

- **Passing one gate, failing the other:** An answer can be 100% accurate on what it mentions while quietly omitting the one constraint that flips your decision.
- **Leading questions:** How you phrase the prompt can nudge the model into agreeing with your assumption instead of checking the facts.
- **Skipping review on high-stakes work:** Set your review bar *before* reading the draft; confident prose makes it tempting to rubber-stamp numbers, dates, or legal/financial claims.

Evidence: Apple Notes (*Claude Certified Associate - Module 3*). Study notes only—not a measured benchmark, lab code test, or claim of completed Anthropic certification. Related: [RAG grounding](/cabinet/ai-security/rag-grounding/) and [Mapping AI workflows and ownership](/cabinet/ai-security/ai-workflow-boundaries/).
