# LLM Internals

Plain-English reference drawers mapping the 6-stage LLM pipeline from raw text through inference and offline training, anchored in *AI/ML Systems: Deep Understanding*.

## Drawers

- [LLM Pipeline in a Nutshell (Overview)](concepts/00-llm-pipeline-overview/notes.md) — End-to-end architecture map, Residual Stream, and inference vs. training phases.
- [Tokens & Embeddings (Stage 1)](concepts/01-tokens-and-embeddings/notes.md) — Chopping text into IDs, starting vectors, and word order.
- [Attention (Stage 2)](concepts/02-attention-cross-token-routing/notes.md) — Query, Key, Value scoring, causal masking, and the KV cache.
- [Normalization & Softmax (Stage 3)](concepts/03-normalization-and-softmax/notes.md) — Turning raw scores into positive percentages summing to 100%.
- [Neural Layers / MLP (Stage 4)](concepts/04-mlp-swiglu-layers/notes.md) — Solo per-token knowledge lookup, gating, and compression.
- [Prediction & Decoding (Stage 5)](concepts/05-prediction-and-decoding/notes.md) — Unembedding, Temperature, tail filters, and state-machine logit masking.
- [Training, Loss & Gradient Descent (Stage 6)](concepts/06-training-loss-gradient-descent/notes.md) — Guessing, scoring mistakes, backpropagation, and nudging weights downhill.
- [Start-to-Finish Walkthrough (One Prompt)](concepts/07-end-to-end-walkthrough/notes.md) — One concrete prompt traced through Stages 1-5 plus one offline Stage 6 update.
