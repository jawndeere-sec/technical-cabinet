# Mapping AI Workflows And Ownership

- Decide what each step produces and who owns the sign-off before you decide where AI fits.

## How it works

Before adding AI to a workflow, map the work into concrete steps with inputs, outputs, and an owner:

```text
AI drafts / summarizes  →  Code computes numbers  →  Human approves & sends
(reversible)               (verifiable)              (accountable)
```

Use AI for synthesis and reversible drafts, use real code for calculations, and keep risk decisions, approvals, and irreversible actions with a human owner. Have a second pass check the workflow map for vague wording or missed edge cases.

## What can go wrong

- **Approval creep:** A great draft does not mean the model is ready to click "send" on its own—judge each step's risk separately.
- **Fake human-in-the-loop:** A step labeled *"AI drafts, human reviews"* silently becomes full automation the moment people start approving drafts without reading them.
- **Prototype outgrowing prompts:** When a small script becomes something others rely on for uptime, security, or integrations, it needs real engineering ownership—not another prompt tweak.

Evidence: Apple Notes (*Claude Certified Associate - Module 4*). Study notes only—not a deployed workflow, lab code test, or claim of completed Anthropic certification. Related: [Task specification and context budgets](/cabinet/ai-security/task-specification-and-context/) and [Verifying AI output against evidence](/cabinet/ai-security/ai-output-verification/).
