---
title: "Neural Layers (MLP / SwiGLU)"
summary: "How each token runs solo through stored knowledge matrices using expand, non-linear gate, and compress."
cabinet: "llm-internals"
order: 4
status: "reference"
---

## The ELI5

After Attention delivers cross-token context, each token steps off the Residual Stream **alone** to run through stored knowledge grids--expanding into a wider workspace, filtering out weak matches, and compressing back down. Roughly two-thirds of a dense LLM's parameters live here.

## Key Terms

- **MLP / FFN (Multi-Layer Perceptron / Feed-Forward Network):** The per-token knowledge block inside each Transformer layer. Unlike Attention, tokens cannot see each other here.
- **Matrix Multiplication (`x @ W`):** Running multiple Stage 2 dot products in parallel against side-by-side column detectors parked inside a weight grid ($W$).
- **Candidate Feature Values:** The raw, unfiltered scores computed by `W_up` for thousands of learned internal properties (e.g., `"is a port number"`, `"relates to SSH"`) *before* the gate decides which ones belong.
- **SwiGLU (`W_up`, `W_gate`, `W_down`):** The modern three-matrix MLP design that runs a candidate path (`W_up`) in parallel with a gating path (`W_gate` + `SiLU`), multiplies them slot-by-slot, and compresses back down (`W_down`).
- **Non-Linear Activation (`SiLU` / `ReLU`):** A filter switch that mutes negative/weak matches near `0` and lets strong positive matches pass through.

## How It Works

1. **Parallel Expand (`W_up` & `W_gate`):** Expands the token vector into a wider intermediate workspace (typically ~2.7x wider) to untangle overlapping concepts.
2. **Gate Filter (`SiLU(gate) * up`):** Multiplies the activated Gate vector slot-by-slot against the candidate feature values, zeroing out false alarms and amplifying true matches.
3. **Compress (`W_down`):** Projects active features back down to Residual Stream width so they can be added onto the bus via `+`.

## Referenced Code

```python
# Core element-wise gating step (with simple ReLU shown for clarity)
def relu(v: float) -> float:
    return max(0.0, v)

def gate_features(gate_raw: list[float], up_candidates: list[float]) -> list[float]:
    return [relu(g) * u for g, u in zip(gate_raw, up_candidates)]
```

## What Can Go Wrong

- **Dropping non-linearity:** Without `SiLU` or `ReLU`, stacking 40 matrix multiplications mathematically collapses into a single linear equation. *Guardrail:* Keep a non-linear switch inside every MLP block.
- **Shape mismatch:** When multiplying `(Rows_A x Cols_A) @ (Rows_B x Cols_B)`, inner numbers must match (`Cols_A == Rows_B`). *Guardrail:* Check matrix shapes before debugging math values.

## Evidence

- **Source:** Lab notebook *AI/ML Systems: Deep Understanding* (Stage 4 notes).
