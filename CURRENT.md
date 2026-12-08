# Current AI Briefing

**Last updated:** 2026-12-08

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 7 - Dec 8)
- **Cohere Transcribe 2 & Transcribe 2 Nano (Dec 7)**: Open-weight ASR models under Apache 2.0. Transcribe 2 (2B params) is the highest-ranked open model on Hugging Face Open ASR Leaderboard (English ~4.39% WER on 7 datasets; multilingual strong). Nano (450M) for on-device. Adds word-level timestamps, auto language detection, verbatim/clean modes. 14 languages. Weights on HF; day-0 Transformers/vLLM support. Tops open models; competitive with closed.
- **NVIDIA Nemotron-Cascade (NeurIPS 2026 Best Paper)**: 14B open reasoning model trained via sequential domain-wise Cascade RL (SFT→RLHF→IF→Math→Code→SWE). Outperforms 671B DeepSeek-R1-0528 on LiveCodeBench; IOI 2025 silver-medal level. 8B/14B checkpoints + datasets on HF. Also Nemotron-Labs-Sigma (8B continuous diffusion, >16 tokens/pass on math/coding, 40k+ downloads).
- **Spirit AI Spirit v1.8 (Dec 7-8)**: Open-source embodied foundation model for robotics. Achieves lower prediction error with 500h pretraining data than prior v1.5 with 5000h. ~25% steeper scaling exponent via data quality/diversity/mixtures. Moz1 zero-shot 40.4% success on 970 trials (66 unseen scenarios); Franka 66.2%. Weights on HF (Moz1 base, Franka fine-tuned); GitHub code.
- **Microsoft Research Asia Freehand (Dec 7)**: Minimalist agent harness (single bash interface, self-editable transcript memory, per-turn resource meter). Beats official Codex/Claude Code/Gemini CLI by ~5.1% avg across 5 benchmarks on frontier models (GPT-6-astra, Claude Opus 5.5, Gemini 4 Carbon) at 49.2% lower cost. MIT-licensed on GitHub/PyPI; paper on arXiv.
- **Qwen4-35B-A3B**: Continues as clear #1 on HF trending (and many GGUF/FP8 variants). Multimodal MoE (~35B/3B active, 1M context, Apache 2.0). Excellent local support.
- **Amazon Ergo**: High on trending (#2-3). Largest US open-weight (1.1T/55B active MoE, 1M context) for coding/agents.
- **Other notables**: MiniMax M4 (2.74T multimodal MoE, weights forthcoming); Ling-3.2-flash (560B/25B active multimodal, MIT); VisionPsy2 sub-1B VLMs still trending; FLUNG 8B flow model discussion continues; Mini-Frontier-Lab benchmark for agentic LLM training (low success rates so far).

### Hugging Face trending (as of Dec 8, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1
2. unsloth/Qwen4-35B-A3B-GGUF
3. Amazon-FMR/Ergo
4. baidu/Unlimited-SVG
5. AtomicChat/Qwen4-35B-A3B-Uncensored-GGUF / others
(Strong Qwen4 dominance with quantized variants; Ergo, MiniCPM5, Inkling-2-Mini, medgemma also active.)

Chinese labs + efficient multimodal/quantized models continue to lead trending. Day-0 inference support excellent.

## Hugging Face & Ecosystem Updates
- Cohere Transcribe 2 native support arriving in Transformers (v5.27+ as cohere_asr_v2).
- NVIDIA open models and NeurIPS highlights (Cascade Best Paper, Sigma diffusion, STRATA climate sim, Alpamayo robotics).
- Spirit v1.8 open robotics weights and code.
- Strong Qwen4 GGUF/FP8/uncensored activity; Ergo climbing.
- Agent tools: Freehand minimal harness; harness adapters for coding agents on HF.
- Open scientific/embodied models expanding (Spirit, prior Molmo 3, MedGemma).

## Research (recent arXiv / HF Papers ~Dec 7-8 focus)
- Freehand: Minimal harness outperforms complex official ones at half cost.
- Nemotron-Cascade: Domain-sequential Cascade RL yields strong small reasoning models.
- Spirit v1.8: Data efficiency improvements rewrite scaling for embodied learning.
- Mini-Frontier-Lab: Benchmark showing agents struggle to fully automate LLM training from scratch (top agents ~3.4% full frontier rate).
- Ongoing: Non-AR generation (flow/diffusion like FLUNG/Sigma), agent safety/harness design, efficient robotics data use, open multimodal MoEs.
- Broader themes from HF Daily Papers: GUI grounding, long-horizon exploration, embodied benchmarks, safety alignment.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 8 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell. Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM/Build free endpoints, Paperspace limited, SageMaker Studio Lab limited.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for Qwen4-35B-A3B, Transcribe 2, Spirit models, FLUNG research, Molmo 3, etc.

**Hosting & tools:**
- Open weights: Qwen4 family, Ergo, Transcribe 2, Spirit v1.8, FLUNG (research), Molmo 3, MedGemma 2, DR Tulu 2, Cascade.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Cline, Freehand (minimal), multi-agent frameworks. Minimal harnesses showing efficiency gains.

## Trending Themes
- Open ASR leadership: Cohere Transcribe 2 topping open leaderboards with practical features.
- Efficient robotics data use: Spirit v1.8 showing better scaling with less data.
- Minimal agent harnesses: Freehand beating complex ones at lower cost.
- NVIDIA open models + Best Paper (Cascade sequential RL, Sigma diffusion generation).
- Continued Qwen4 multimodal MoE dominance on HF trending and local deployment.
- Non-autoregressive / parallel generation paradigms (flow matching, continuous diffusion).
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical.
- Always independently verify benchmarks, licenses (esp. NC for some research models), VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
