# Current AI Briefing

**Last updated:** 2026-12-09

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 8 - Dec 9)
- **OmAI VLX-Decide (Dec 8)**: Edge-native multimodal model completing the VLX matrix (perception → localization → decision → action). Direct-scoring design cuts edge decision latency from >2000ms to 97ms. 27B version tops MADI benchmark at 85.9 (ahead of Gemini 3.8 Flash 70.4); 2B at 80.35. Text Decision Index 75.1. Open-sourced on Hugging Face and GitHub (om-ai-lab). Used in robot dogs, drones, cameras, AI PCs.
- **NVIDIA at NeurIPS 2026**: Nemotron-Cascade (14B sequential Cascade RL) wins Main Track Best Paper. 14B outperforms 671B DeepSeek-R1-0528 on LiveCodeBench; IOI 2025 silver. Checkpoints + data on HF. Nemotron-Labs-Sigma (8B continuous diffusion, >16 tokens/pass on math/coding, 40k+ downloads). STRATA climate sim (50x less energy for 24h global 5km sims). Alpamayo 2 Edge robotics VLA.
- **Spirit AI Spirit v1.8 (Dec 7-8)**: Open embodied foundation model. Lower prediction error with 500h pretraining than v1.5 with 5000h. Moz1 zero-shot 40.4% success (970 trials); Franka 66.2%. Weights on HF; GitHub code.
- **Ai2 SPECTER3 (Dec 8)**: Family of scientific/patent embedding models (270M to 4B, Matryoshka, late-interaction). Apache 2.0 on HF. Trained on SPECTER-Bench, beats SPECTER2.
- **Qwen4-35B-A3B**: Continues clear #1 on HF trending (and GGUF/FP8/uncensored variants). Multimodal MoE (~35B/3B active, 1M context, Apache 2.0). Excellent local support. MiniMax M4 (2.74T multimodal MoE) and Amazon Ergo (1.1T/55B active) also high.
- **Other notables**: Muse Ember 1.1 (Meta), Gemini Nano Banana 3 (image gen with RGBA/layers/SVG/8K), FrontiersMind NandiBERT (multilingual 150M/450M for low-resource enterprise, 17 languages), LingDT-Decision-Fast-1.0, GEN-1.6 robotics.

### Hugging Face trending (as of Dec 9, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1 (~7K likes, high downloads)
2. unsloth/Qwen4-35B-A3B-GGUF
3. Amazon-FMR/Ergo
4. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF / baidu/Unlimited-SVG
5. Other Qwen4 GGUF variants, cellgemma, etc.
(Strong Qwen4 dominance with quantized variants; Ergo climbing; Chinese labs lead open uptake.)

Chinese labs + efficient multimodal/quantized models continue to lead trending. Day-0 inference support excellent.

## Hugging Face & Ecosystem Updates
- OmAI VLX-Decide and Spirit v1.8 open robotics/physical AI weights and code on HF/GitHub.
- NVIDIA open models and NeurIPS Best Paper (Cascade sequential RL, Sigma diffusion, STRATA climate, Alpamayo).
- Ai2 SPECTER3 scientific embeddings open on HF.
- Strong Qwen4 GGUF/FP8/uncensored activity; Ergo high on trending.
- HF SSH key rotation (post-quantum hybrid options) on Dec 9.
- Transformers support continuing for recent models (Qwen4, Cohere ASR, etc.).

## Research (recent arXiv / HF Papers ~Dec 8-9 focus)
- OmAI VLX-Decide: Edge decision latency and MADI SOTA for physical AI loop.
- Nemotron-Cascade: Domain-sequential Cascade RL yields strong small reasoning models that beat larger teachers on coding.
- Spirit v1.8: Data efficiency improvements rewrite scaling for embodied learning.
- SPECTER3: Improved scientific embeddings beating prior SPECTER.
- Mini-Frontier-Lab (Meta): Agents given 8 GPUs struggle on open-ended LLM training tasks (best ~3.4% expert bar success).
- Ongoing: Non-AR generation (flow/diffusion like FLUNG/Sigma), agent safety/harness design, efficient robotics data use, open multimodal MoEs, sparse attention (MiniMax MSA2).
- Broader: Agent evaluation under scrutiny, mobile agent safety, long-context efficiency papers.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 9 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell. Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM/Build free endpoints, Paperspace limited, SageMaker Studio Lab limited, ModelScope free quotas.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for Qwen4-35B-A3B, Spirit models, Transcribe 2, SPECTER3, etc.

**Hosting & tools:**
- Open weights: Qwen4 family, Ergo, Spirit v1.8, VLX-Decide, SPECTER3, Transcribe 2, Cascade, Molmo 3, etc.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Cline, Freehand (minimal), multi-agent frameworks. Minimal harnesses showing efficiency gains.

## Trending Themes
- Edge/physical AI decision models: OmAI VLX-Decide completing perception-to-action with low latency and open weights.
- NVIDIA open research + Best Paper: Cascade sequential RL for efficient strong small models; Sigma parallel generation; climate/robotics tools.
- Continued Qwen4 multimodal MoE dominance on HF trending and local deployment.
- Efficient robotics data use: Spirit v1.8 showing better scaling with less data.
- Scientific embeddings: Ai2 SPECTER3 open family beating prior art.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical.
- Always independently verify benchmarks, licenses (esp. NC for some research models), VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
