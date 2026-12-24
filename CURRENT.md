# Current AI Briefing

**Last updated:** 2026-12-24

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 23 – Dec 24)
- **Z.ai / Zhipu GLM-5.4** (open weights Dec 23): First flagship built on Loop Transformer architecture. ~754B parameters (MoE-style with sparse routing). Middle 28 layers loop twice per forward pass (78 distinct layers → 106 effective layer passes) with per-token gated updates, hybrid KV cache, and index reuse for efficiency. Claims intelligence comparable to 2T–3T parameter models. 1M-token context, up to 128K output, native text + image/video input. Framed as start of “Generalized Coding.” Open weights on Hugging Face (zai-org/GLM-5.4, MXFP8 ~780GB default + BF16 ~1.5TB). Day-0 support for SGLang, vLLM, TokenSpeed, Transformers. API available (~$1.40/$4.40 per M tokens). License: other (review commercial terms; some reports note revenue caps). Technical report arXiv 2602.15763. Some early scores place it competitively on AA Intelligence Index (~37 in one report).
- **NVIDIA Nemotron-Labs Dory2.0-4B** (Dec 22, still trending): 4B looped hybrid Gated DeltaProduct + attention model. Shared 24-layer recurrent block runs 1–4 times (elastic inference compute). NVIDIA reports AIME25 rising 74.8 → 94.6 and SWE-bench Verified 47.1 → 65.5 from 1 to 4 loops, with fewer output tokens at higher loops. 256K context. Weights in BF16, NVFP4, GGUF under OpenMDW-1.1. Self-speculative decoding possible.
- **Other HF drops**: Meta FAIR CoWTracker2 (sparse point tracker, non-commercial), Telegram TinyASR (INT4 on-device ASR, 75 languages), SenseTime SenseNova-Decision-4B, InclusionAI Agent-Venus family, etc.
- **Continuing strong**: Mistral 5 Flash/Nano (NemoChonk) open MoEs with NVIDIA, Moonshot Kimi K3.2 Flash (weights pending), Meta Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4 series, NVIDIA Cascade-3.

### Hugging Face trending (as of Dec 24, 2026)
Strong activity around GLM-5.4 (new), NemoChonk Nano/Flash, Muse Glimmer, DeepSeek V4.1 Flash, Qwen4, Dory2.0 GGUFs, and various quantizations. Daily Papers led by WorkX (privacy-first desktop agent), Nested-MoE, and agent/memory papers.

## Hugging Face & Ecosystem Updates
- GLM-5.4 launch with full local serving support (vLLM/SGLang day-0) and technical report.
- Loop architectures gaining visibility (GLM-5.4 flagship + Dory2.0 small model).
- HF Local LLM Leaderboard preview for quantized coding/agent tasks.
- Active community quantizations and fine-tunes appearing quickly for major releases.

## Research (recent arXiv / HF Papers ~Dec 23-24 focus)
- Top HF Daily Papers: WorkX (privacy-first + cost-efficient desktop agent via local-cloud mix), Nested-MoE (model family across memory budgets from one MoE), BeyondDRC (stress-testing LLM agents on analog IC layout), AlienLab (counterfactual scientific discovery), Learning What to Remember (dedicated memory writers for long-term agents).
- Paper: Situational context outperformed chain-of-thought by 0.33 points in LLM decision quality across scenarios.
- Ongoing: agent memory, self-improvement, world models, efficiency, benchmarks for specialized domains (IC layout, genetics, etc.).
- GLM-5 technical report emphasizes transition from vibe coding to agentic engineering.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 24 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota.
- Google Colab free: T4 when available (up to ~12 h, not guaranteed).
- Hugging Face ZeroGPU: Short shared Blackwell slices (useful for Gradio demos; ~5 min/day free).
- Modal: $30 free compute credits/month on Starter.
- NVIDIA NIM free endpoints, Google AI Studio, Groq free tier, OpenRouter free routes, Cloudflare Workers AI — all still available.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama, muse-inference, etc. remain excellent. GLM-5.4 now has day-0 support in major engines (large VRAM required: multi-GPU).

**Hosting & tools:**
- Priority open weights: GLM-5.4 (server-scale), Dory2.0-4B (small looped), Mistral NemoChonk, Muse Glimmer, DeepSeek V4.1 Flash, Qwen4.
- Agent tooling: continued focus on local-cloud hybrids (WorkX), memory systems, verification, and long-horizon agents.

## Trending Themes
- Loop / recurrent architectures for deeper reasoning without parameter scaling (GLM-5.4 flagship + Dory2.0).
- Efficient open MoEs and domestic silicon optimization continuing (Chinese labs + Mistral/NVIDIA).
- Privacy-first and cost-efficient local-cloud agents.
- Specialized agent capabilities (coding, research loops, IC design, genetics).
- Stable free compute + strong local inference stacks for practical developer use.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use. Security of agent skills and third-party tools requires diligence.*
