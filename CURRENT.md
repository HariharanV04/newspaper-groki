# Current AI Briefing

**Last updated:** 2026-12-31

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 30 – Dec 31)
- **inclusionAI / Ant Group LLaDA3.0-Air-Preview** (weights open Dec 30, MIT): 125B total / 5.5B-active MoE vision-language model built on Ling-3.2-Air. Uses block-diffusion self-speculative decoding (drafts token blocks in parallel, verifies with single AR pass on same weights — no separate draft model). Claims 3.27× end-to-end speedup on general tasks, 2.44× per step on agentic, 2.58× on VLM vs plain AR. Native 262K context (optional 4× YaRN to ~1M, multimodal near extended length unverified). Author scores: 93.33 AIME 2026, 86.11 GPQA Diamond, 73.03 Terminal-Bench 2.1, 51.98 SWE-bench Pro, 90.82 OmniDocBench. ~233 GiB BF16; SGLang serving. Strong open reasoning/coding/tool-use VLM.
- **China Telecom Xing4.1-Flash** (open Dec 30, Apache-2.0): 285B total / 17B-active MoE (MLA + DSA + IndexShare) for agentic coding and long-horizon agents. Native 1M context. Trained on 8,192 Huawei Ascend 910C chips with MindSpore. Weights loadable in Transformers / SGLang / vLLM. Focused on coding agents.
- **OpenBMB MiniCPM-o 5.5** (weights open ~Dec 29, Apache-2.0): Continues as the standout open full-duplex omni-modal agent. 35B-A3B MoE that simultaneously listens, sees, speaks, thinks, and acts (live video + audio perception while generating speech and calling tools; supports barge-in). Optimized to ~7.58 GiB for real-time on M4 iPad. Ships BF16/GGUF/GPTQ/AWQ + draft model. Day-0 vLLM-Omni / SGLang-Omni / llama.cpp-omni. Strong author scores on Omni-StreamingEval, FDB, OmniLiveAct, τ-Voice.
- **Alibaba Qwen-Image-3.5** (API launch Dec 30): Unified text-to-image, image-to-image, and multi-turn editing model. Supports up to 10 reference images, region/mask/brush control, claims pixel-level consistency across 100+ edit rounds, native RGBA. API-only.
- **Alibaba Qwen-Audio-4 family** (Dec 30): Qwen-Audio-4-Live for real-time full-duplex voice conversations with parallel tool delegation; upgraded TTS (130+ languages) and ASR (speaker separation, 150+ languages). Part of post-training on Zhenwu chips.
- **Continuing strong from prior days**: inclusionAI LLaDA3.0-Live (full-duplex S2S), Sand.ai MAGI-2 (482B joint video+audio), Ling-3.3-flash, vLLM-SR mobius-1-flash, DT-OCR-1.0, Marlin series, Hy4.1-flash, GLM-5.4, Muse-Glimmer-1.5.

### Hugging Face trending (as of Dec 31, 2026)
Top models include TelegramMessenger/TinyASR (#1, on-device multilingual ASR), FermionResearch/Neutrino-2, openbmb/MiniCPM-o-5_5 (rising strongly), Qwen/Qwen4-35B-A3B, meta-models/Muse-Glimmer-1.5-30B, zai-org/GLM-5.4, sand-ai/MAGI-2, neuphonic/neutts-mini-1, tencent/Hy4.1-flash, mistralai/NemoChonk-Nano, inclusionAI/Ling-3.3-flash. Heavy activity in ASR, full-duplex/omni agents, video generation, and efficient Chinese open MoEs.

## Hugging Face & Ecosystem Updates
- Wave of practical open full-duplex / omni-modal and self-speculative decoding models (MiniCPM-o 5.5, LLaDA family).
- New large agentic coding MoEs (Xing4.1-Flash) and image editing consistency advances (Qwen-Image-3.5).
- Strong day-0 inference support (SGLang, vLLM, Transformers, llama.cpp-omni) across recent opens.
- Continued Chinese open-model dominance on trending and downloads.

## Research (recent arXiv / HF Papers ~Dec 30-31 focus)
- Top / highly upvoted HF Daily Papers: When Agents Can Rewrite Model Weights (coding agents editing weights without gradients — limited reasoning gains, stronger on format/repair/architecture); GWM-Elysium-v1 (agent-driven real-time omni streaming world models); DECAF (cost-based dynamic agentic planning under budget constraints); SQLAct (SQL as succinct action space for web agents); FocalRL and related agentic RL improvements; PixelWorld / world-model advances; robotics privileged distillation (Robota-PD).
- Themes: agent self-modification of weights/harnesses, cost-aware planning, succinct tool/action spaces, interactive world models, efficient real-time multimodal agents.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 31 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota for training/experiments.
- Google Colab free: T4 when available (up to ~12 h sessions).
- Hugging Face ZeroGPU: Short daily quota (~5 min free) on shared RTX PRO 6000 Blackwell for Gradio demos; limited free Spaces hosting.
- Modal: $30 free compute credits/month on Starter.
- Fireworks AI: Free training on Inkling 2 Small and GLM-5.3-Flash through Jan 7, 2027.
- NVIDIA NIM free endpoints, Google AI Studio, Groq free tier, OpenRouter free models, Cloudflare Workers AI (10k Neurons/day) — all stable.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama, MLX, vLLM-Omni excellent. MiniCPM-o 5.5, Marlin, Neutrino-2 practical on consumer/edge (including Apple Silicon); large models (LLaDA3 Air, Xing, MAGI-2, Ling, GLM) need multi-GPU or API.

**Hosting & tools:**
- Priority opens for local/self-host: MiniCPM-o 5.5 (full-duplex omni), LLaDA3.0-Air-Preview / LLaDA3.0-Live, Marlin series, Neutrino-2, Muse Glimmer, Qwen4 variants, Hy4.1-flash.
- Strong serving recipes available for new MoEs via SGLang/vLLM.
- Diffusers continue advancing browser/local generation paths.

## Trending Themes
- Open full-duplex / omni-modal agents and self-speculative decoding for speed (MiniCPM-o, LLaDA family).
- Agentic coding and long-horizon MoEs trained on domestic chips (Xing4.1-Flash) alongside continued Chinese open dominance.
- Interactive world models, agent weight/harness self-modification, and cost-aware planning in research.
- Efficient local models + stable free compute enabling rapid experimentation; large generative models still multi-GPU/API.
- Image editing consistency and real-time voice/audio advances (Qwen family).

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims. Community licenses may restrict use. Security of agent tools requires diligence.*
