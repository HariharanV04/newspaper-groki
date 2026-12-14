# Current AI Briefing

**Last updated:** 2026-12-14

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 13 - Dec 14)
- **OpenAI GPT-6.3 Astra** (continuing rollout/impact): Tops Terminal-Bench 4.1 (67.3%), strong Agent Arena (#2 or close, 1385 pts in one report), BenchLeader Index ~84.9 (max). Native audio/video, persistent mode (>24h autonomous), 3x ChatGPT limits at same pricing ($8/$40). Available in ChatGPT, Codex, API, GitHub Copilot, Amp, Perplexity. Low cost per task vs rivals. System card notes Critical cyber / High bio/self-improve.
- **Amazon Ergo 1.0 1211**: Added to BenchLeader (Dec 13); open-weight frontier MoE (1.1T / 55B active, 1M context). No independent results yet.
- **UkisAI Swift-Qwen4-35B-A3B-Basalt**: Single-file packs (weights + tokenizer + vision + MTP drafter + DFlash) for NVIDIA Blackwell (sm_120). NVFP4 34.38 GB (fits experts on 32GB RTX 5090/DGX Spark), MXFP8 61.87 GB. Claims fewer thinking tokens, better Terminal-Bench. Apache-2.0. Also GGUF from bartowski.
- **QUASAR-QAT Qwen4-35B-A3B-GGUF**: First quantization-aware-training GGUFs. Q4_K_M (21.54 GB) claims exact BF16 tie on GPQA-Diamond (81.8%) and better AIME. Standard GGML types, Apache-2.0. Multiple sizes.
- **Ai2 MolmoAct2**: Open robot action reasoning model + 720-hour dual-arm dataset. Vision-language core strong on embodied reasoning (63.8% avg vs GPT-5 45%).
- **Shanghai Innovation Institute ETA0-27B**: Open robot arm control model (Apache 2.0, based on Qwen3.8-27B). Look-think-act-check loop; ~80% sim success. Compressed version on RTX 5090. HF + GitHub OpenETA.
- **Aleph Alpha Bienenelfe-Mini**: Post-training checkpoints (SFT + RL stages) opened for the English-German research MoE (~11.9B / 0.65B active). Apache 2.0.
- **mrfakename/overtone**: Small (18-30M) audio restorer for MP3/AAC/etc. to 48kHz stereo. Flow-matching, runs on laptop/CPU. Apache-2.0, experimental.
- **Google**: Magenta Realtime 3 (audio-to-audio, CC-BY-4.0), Nano Banana 3 (image with transparency), MoGe-2/3 depth estimation models on HF.
- **Hugging Face**: Shipping first Microduck robots (small bipeds); aiming for 5k in December. Transformers 5.27+ support, TRL tree-packing for Qwen4 (6.4x faster), Unsloth Qwen4 fixes.
- Ongoing: Qwen4-35B-A3B and variants (including ThinkingCap, Fable-5-Coding-Distilled) dominate HF trending and downloads. Direct3D-v3 rising for 3D. ACE-Music-V1-Flash, Nanbeige, Cohere Transcribe still active.

### Hugging Face trending (as of Dec 14, 2026)
1. **Qwen/Qwen4-35B-A3B** (and FP8/GGUF/quant variants) — still clear leader
2. Quantized/distilled variants (ISTA-DASLab, unsloth, AtomicChat, Basalt, QUASAR-QAT, ThinkingCap, Fable coding)
3. **Direct3D-v3** (Comfy-Org, image-to-3D) — newly rising
4. ideogram-ai/Ideogram-4.6-dev, Cohere Transcribe 2, Nanbeige4.3-3B, ACE-Music-V1-Flash
(Strong Qwen4 dominance + rising 3D and specialized audio/robotics models.)

## Hugging Face & Ecosystem Updates
- Quantization wave for Qwen4: Basalt single-file Blackwell packs + QAT GGUFs claiming near-BF16 quality.
- Robotics/action models: MolmoAct2, ETA0-27B, Microduck hardware shipping.
- Audio: Overtone restorer, Magenta Realtime 3, ACE-Music continuing.
- Day-0/strong support in Transformers, vLLM, llama.cpp, Unsloth, Ollama for recent opens.
- HF Hub: Container Repos, Inference Providers via OpenRouter, improved search.

## Research (recent arXiv / HF Papers ~Dec 13-14 focus)
- **CMU Structured Agent Distillation**: Splits ReAct into [REASON]/[ACT] spans with separate KL + gradient projection. Small students retain teacher decision quality (e.g. +4.3% on ALFWorld). Accepted AAMAS 2026.
- **Mini-Frontier-Lab**: Agents automating full AI research + training LLMs from scratch reach expert bar on only ~1-3.4% of tasks (preprint arXiv:2612.17333).
- HF Daily Papers: 3D Coding: Foundations... still high/top; PyRUA-Coder (real-time robot-use agent); Understanding Latent Knowledge in Foundation Models.
- Meta Universal Brain Model (five types of brain signals / neuroimaging).
- Ongoing: agent harnesses (Harness² from Google/Northwestern — rule screening without weight changes), belief-grounded agents, video generation consistency (Object Anchor), multimodal search.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 14 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell. Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Paperspace limited, SageMaker Studio Lab limited.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for new open models including Qwen4-35B-A3B (Basalt/QAT), ZAYA, Nanbeige, LFM3, Kanana, ACE-Music, ETA0, etc.
- Promos: Claude Duet $500/week credit (Dec 10–Jan 8 for eligible paid users); various startup GPU credits (Together, fal, Baseten, etc.).

**Hosting & tools:**
- Open weights: Qwen4 family + new quants, Nanbeige, LFM3, ZAYA, Kanana, ACE-Music, Dexter, Inkling, Clef 2, ETA0, MolmoAct2, etc.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama / Unsloth support. HF Spaces / Gradio + ZeroGPU for free high-end demos.
- Coding/agent tools: GitHub Copilot (GPT-6.3 Astra GA + Decision Models preview), Claude Code / Duet, OpenAI Codex, Cursor, Cline, Amp (persistent mode), Hermes Agent v1.0.3.
- Decision models: Cloudflare Clef 2, GitHub Copilot decision models (structured scoring/routing).

## Trending Themes
- Frontier persistent agents + cost efficiency: GPT-6.3 Astra's long-horizon mode and strong coding at low cost continue to lead.
- Efficient open models & quantization: Qwen4-35B-A3B wave with Basalt single-file Blackwell packs and QAT GGUFs claiming near-lossless quality. Local deployment remains practical.
- Robotics & embodied AI: MolmoAct2, ETA0-27B robot control, Microduck hardware, world-action models.
- 3D & multimodal: Direct3D-v3 rising, depth models (MoGe), spatial VLMs.
- Fully open research models and limits of automation: Mini-Frontier-Lab low expert success; structured distillation for smaller agents.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
