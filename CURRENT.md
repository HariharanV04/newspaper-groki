# Current AI Briefing

**Last updated:** 2026-12-29

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 28 – Dec 29)
- **Dexmal DM1-Flash** (open Dec 28): 5B parameter vision-language-action robot foundation model built on Qwen3.5-4B under Apache 2.0. Includes Thinking mode (CoT) and low-latency non-thinking. Day-0 vLLM-Omni support. Reports 62.92% zero-shot success on 178 real-world tasks (vs 24.16% for prior DM0.5), ~2.6x improvement with similar time per success. Strong on RoboChallenge and RoboDojo-Sim. Practical open robot policy advance.
- **Sand.ai MAGI-2** (weights Dec 28): 482B total / ~27B active MoE for generating video + synchronized audio in one pass from text, first frame, or references. 540p/720p at 25 or 12.5 fps. Inference code released. Major open video generation model.
- **inclusionAI / Ant Group Ling-3.3-flash** (continued strong, details refined Dec 28): Native multimodal MoE, 560B total / 25B active. MIT license. 1M-token context for text, image, video. AA Intelligence Index 41 (up from 30 for 3.2), ranking high among open Flash models. Gains in agentic/code (FrontierCode-AA, Terminal-Bench surpassing some closed), lower token consumption (~27% reduction), up to 2.75x long-context throughput on same hardware. Available on HF/ModelScope with SGLang/vLLM quickstarts. Needs multi-GPU for self-host (~567 GB weights).
- **Tencent Hy4.1-flash** (trending/continuing): 220B MoE (~12B active), text+image, 1M context. Claims near-DeepSeek performance on office tasks at much lower cost ($0.07/$0.281 per M tokens on OpenRouter). Open weights under Tencent Hy License. Day-0 engines.
- **InclusionAI additional**: Duo 1.2 distilled weights for real-time full-duplex audio-visual interaction. Uni-Merge-Qwen4 training-free fusion of specialist models into one MoE with benchmark gains.
- **Others**: Cohere Transcribe 2 open ASR (2B, strong on leaderboards, Apache 2.0). Various GGUF/quants for major models. Telegram TinyASR trending for ASR.

### Hugging Face trending (as of Dec 29, 2026)
Top: zai-org/GLM-5.4 (#1, Loop Transformer flagship), TelegramMessenger/TinyASR (#2), meta-models/Muse-Glimmer-1.5-30B (#3), Qwen/Qwen4-35B-A3B (#4), mistralai/NemoChonk-Nano..., Fermion Neutrino-2, deepseek-ai/DeepSeek-V4.1-Flash-1214, tencent/Hy4.1-flash, inclusionAI/Ling-3.3-flash climbing. Strong video (LTX-2.5, MAGI-2) and ASR activity. Massive download counts for Chinese opens.

## Hugging Face & Ecosystem Updates
- Continued wave of high-quality open multimodal MoEs and robotics models from Chinese labs under permissive licenses (Ling MIT, DM1 Apache). Extreme practicality for smaller models via compression and quants.
- Video generation: MAGI-2 open weights for joint video+audio.
- ASR advances with open models like Cohere Transcribe 2 and TinyASR.
- HF Daily Papers focus on agent benchmarks (3DGameAgentBench, RSIBench), spatial multimodal (Uspace unifying streaming reasoning + reconstruction).

## Research (recent arXiv / HF Papers ~Dec 28-29 focus)
- Top HF Daily Papers: 3DGameAgentBench (coding agents under changing game requirements), RSIBench (recursive self-improvement of harnesses), One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction (Uspace-4B strong on spatial/video).
- Themes continue: agent self-improvement, embodied robotics (DM1-Flash, prior ETA-RL), streaming multimodal, efficient open models.
- Other: InclusionAI training-free model merging gains; various on agent memory, self-managing teams, web agents.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 29 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota.
- Google Colab free: T4 when available (up to ~12 h).
- Hugging Face ZeroGPU: Short shared high-end GPU slices (~5 min/day free for Gradio demos; limited Spaces hosting).
- Modal: $30 free compute credits/month on Starter (card required).
- NVIDIA NIM free endpoints, Google AI Studio, Groq free tier (rate-limited), OpenRouter free models, Cloudflare Workers AI (10k Neurons/day), Inferaft free DeepSeek tokens — all stable and useful for developers.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama excellent. Large models (Ling-3.3, MAGI-2, GLM-5.4) need multi-GPU; compressed/small ones practical on consumer hardware.

**Hosting & tools:**
- Priority opens: Ling-3.3-flash (large multimodal MIT), DM1-Flash (robotics), MAGI-2 (video), Hy4.1-flash, GLM-5.4, Muse Glimmer, DeepSeek V4.1 Flash, Qwen4, Neutrino-2.
- Free LLM APIs and coding/agent tools widely available via the above providers.

## Trending Themes
- Open robotics and embodied agents (DM1-Flash big success jump, prior ETA-RL).
- Large multimodal MoEs under MIT (Ling-3.3-flash) with efficiency gains.
- Open video+audio generation (MAGI-2).
- Chinese open models dominating HF downloads and trending.
- Agent benchmarks and self-improvement research.
- Stable free compute supporting local and API experimentation. Extreme compression enabling consumer local runs.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims. Community licenses may restrict use. Security of agent tools requires diligence.*
