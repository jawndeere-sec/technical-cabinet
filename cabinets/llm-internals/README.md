# LLM Internals

Plain-English reference drawers mapping the 6-stage LLM pipeline from raw text through inference and offline training, anchored in *AI/ML Systems: Deep Understanding*.

## Drawers

- [LLM Pipeline in a Nutshell (Overview)](concepts/00-llm-pipeline-overview/notes.md) — End-to-end architecture map, Residual Stream, and inference vs. training phases.
- [Tokens & Embeddings (Layer 0)](concepts/01-tokens-and-embeddings/notes.md) — Layer 0 tokenization, built-in embedding table ($W_E$), and positional signals.
- [Attention (Cross-Token Routing)](concepts/02-attention-cross-token-routing/notes.md) — Query, Key, Value scoring, causal masking, and the KV cache.
- [Normalization & Softmax](concepts/03-normalization-and-softmax/notes.md) — Logits, Euler's number ($e^x$), and probability normalization.
- [Neural Layers (MLP / SwiGLU)](concepts/04-mlp-swiglu-layers/notes.md) — Per-token knowledge lookup, matrix multiplication, and SwiGLU gating.
- [Prediction & Decoding (The Exit)](concepts/05-prediction-and-decoding/notes.md) — Unembedding ($W_U$), Temperature, tail filters, and state-machine logit masking.
- [Training, Loss & Gradient Descent (Offline Only)](concepts/06-training-loss-gradient-descent/notes.md) — Cross-Entropy Loss, backpropagation, and gradient descent (`AdamW`).
