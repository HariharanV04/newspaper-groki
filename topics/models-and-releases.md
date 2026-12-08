# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-08

---

## New / Stabilizing Infrastructure (Dec 7-8)

### Cohere Transcribe 2 & Transcribe 2 Nano (Dec 7, 2026)
- **Type:** Open-weight automatic speech recognition (ASR). Transcribe 2: 2B parameters; Nano: 450M. Apache 2.0. 14 languages (incl. French, Arabic, Mandarin, Japanese).
- **Role:** Highest-ranked open model on HF Open ASR Leaderboard (English ~4.39% WER on 7 datasets). Adds word-level timestamps, automatic language detection, verbatim or clean transcripts. Strong throughput (thousands x real-time). Nano for consumer/edge devices.
- **Status:** Weights on Hugging Face. Day-0 support in Transformers (cohere_asr_v2) and vLLM. Available via Cohere API/Model Vault. Demo Space.

### NVIDIA Nemotron-Cascade (NeurIPS 2026 Best Paper, Dec 7)
- **Type:** Open reasoning models (8B/14B). Trained with sequential domain-wise Cascade RL (SFT → RLHF → IF-RL → Math RL → Code RL → SWE RL).
- **Role:** 14B-Thinking outperforms 671B DeepSeek-R1-0528 on LiveCodeBench; reaches IOI 2025 silver-medal performance. Strong coding/reasoning.
- **Status:** Checkpoints and stage datasets on Hugging Face. Open.

### NVIDIA Nemotron-Labs-Sigma (Dec 7)
- **Type:** 8B continuous diffusion / non-autoregressive text model. First in class on HF built on Nemotron tools.
- **Role:** Generates blocks of text from noise in parallel (>16 tokens per pass on math/coding). High downloads.
- **Status:** Open weights on Hugging Face.

### Spirit AI Spirit v1.8 (Dec 7-8, 2026)
- **Type:** Open-source embodied / Vision-Language-Action foundation model for robotics.
- **Role:** Superior data efficiency — lower prediction error with 500 hours pretraining than prior v1.5 with 5,000 hours. ~25% steeper scaling exponent via optimized data quality, diversity, and mixtures. Moz1: 40.4% zero-shot success on 970 trials (66 unseen scenarios). Franka: 66.2%.
- **Status:** Weights on HF (Spirit-v1.8-Moz1 base, Spirit-v1.8-Franka fine-tuned). Code and tools on GitHub.

### Microsoft Research Asia Freehand (Dec 7)
- **Type:** Minimalist agent harness. Single bash interface + self-editable transcript memory + per-turn resource meter. ~200 words of instructions.
- **Role:** Outperforms official Codex, Claude Code, and Gemini CLI harnesses by ~5.1% average on 5 benchmarks with frontier models, while cutting cost by ~49%.
- **Status:** MIT-licensed on GitHub (microsoft/FreeHand) and PyPI. Paper on arXiv.

### Qwen4-35B-A3B (ongoing as of Dec 8)
- Continues as clear #1 on HF trending with strong GGUF/FP8/uncensored activity. Multimodal MoE (~35B total / ~3B active), 1M context, Apache 2.0. Excellent local inference support.

### Amazon Ergo (ongoing)
- Remains high on trending. Largest US open-weight model (1.1T / 55B active MoE, 1M context) for coding and agents.

## New / Stabilizing Infrastructure (Dec 6-7)

### Black Forest Labs FLUNG 8B (Dec 4-6, 2026) — continued attention
- **Type:** Language flow model (variational flow matching). First text model from the FLUX team. Trained from scratch on ~1T open-source tokens. 7.9B params (9.0B with embeddings). Qwen3 tokenizer.
- **Role:** Non-autoregressive generation via parallel refinement of 128-token blocks (drafts as noise, refines in parallel). ~4.8 tokens/fwd default (up to 6.5 with early stop/32 steps). Competitive with open discrete diffusion on math, code, instruction following. Distillable for up to 13x speedup vs full model. Better parallel decoding quality retention than discrete diffusion at matched scale.
- **Status:** Weights on HF (black-forest-labs/flung-8b). CC BY-NC 4.0 (non-commercial research artifact). Paper on arXiv ("Towards Training Your Language Flow Model from Scratch", 2612.06003). Live Space demo available. Research-oriented; not for production. Gaining discussion as viable alternative paradigm.

### Ai2 DR Tulu 2 (Dec 1, ongoing)
- **Type:** Fully open deep research agent. DR-Tulu2-4B (4B params, no distillation, RL from Qwen3.5-4B). 128k context, up to 150 tool calls. Built with DR-Anything for simulated environments.
- **Role:** SOTA among open DR agents on 9/10 benchmarks. +9.7 pts avg over Tongyi DeepResearch (+ summarizer) across web/finance/science. Beats larger Nemotron-based agent by >8 pts. Within 0.9 of Qwen3.5-397B on average. Trained in simulated environments with no observed sim-to-real gap. Costs ~$17 vs thousands on live APIs.
- **Status:** Weights, code, simulated environments, tech report fully released (HF/GitHub). Full reproducibility for researchers. Apache-friendly.

### Qwen4-35B-A3B (Alibaba / Qwen, Dec 3-4, ongoing as of Dec 7)
- **Type:** First open-weight model in the Qwen4 series. Native multimodal Mixture-of-Experts (35B total / ~3B active parameters per token), 1,048,576-token context. Supports text, image, and video inputs. Apache 2.0.
- **Role:** Efficient high-capability multimodal reasoning and long-context work. Designed for deployment trade-offs around memory, latency, and capability. Early community feedback strong; GGUF and FP8 variants available. Still #1 on HF trending.
- **Status:** Weights on Hugging Face. Day-1 support in Transformers, llama.cpp, Ollama, and vLLM. FP8 quantized weights released (compatible with major frameworks). API pricing ~$0.06 input / $0.36 output per million tokens. Strong GGUF activity including uncensored variants.

### Hugging Face Transformers v5.26.0 (Dec 4)
- Native support for Qwen4 / Qwen4 MoE, Ai2 Molmo 3, WeatherNext 2, Liquid Codec. No trust_remote_code needed for these. Breaking refactors to RotaryEmbedding and Indexers; kernels to mamba-ssm v6 and flash-attn4 v2.

*Note: Full historical entries remain below this refined top section. Older items are retained for continuity and marked as ongoing where still relevant. See git history for complete prior content.*
