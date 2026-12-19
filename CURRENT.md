# Current AI Briefing

**Last updated:** 2026-12-19

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 18 - Dec 19)
- **Meta Muse Glimmer 1.5** (Dec 18): 30B dense open-weight multimodal model under Apache 2.0. Text/image/video input, text output, 1M-token context. Optimized for local agentic and coding work on a single consumer GPU or 32GB Mac (M4/M5). Leads all models under 40B on Artificial Analysis Intelligence Index v5.1 (score 31, up dramatically from 6). Strong agentic coding gains (DeepSWE v1.1 ~74.1, Terminal-Bench 4.1-AA ~34.9). Ships with INT4 (Apple/older NVIDIA/AMD/CPU) and NVFP4 (Blackwell) quantized checkpoints (~22 GiB weights + 1M KV cache). Open `muse-inference` engine + day-0 support paths in vLLM/SGLang/Transformers/llama.cpp. Available on Hugging Face (meta-models) and dev.meta.ai. Ideal for privacy-focused local agents.
- **Google Gemini Helium** (Dec 18): New midrange general-purpose model succeeding Gemini 4 Hydrogen. Strong on AutomationBench v1.5 (52%, ahead of prior midrange and some larger models). Better for high-volume coding and subagent workloads; supports multiple thinking levels; lower output token usage. Pricing competitive for volume.
- **OpenAI GPT-Live-1.2** (Dec 18): Full-duplex live video + audio model. Switched as default for ChatGPT voice mode. Simultaneously listens, speaks, and sees (with screen sharing). Improved performance in noisy environments and with multiple speakers. Available in ChatGPT and OpenAI API.
- **Mistral 5 Nano & Flash (NemoChonk family)** (still highly relevant from Dec 17): Open-weight MoE previews co-pretrained with NVIDIA / Nemotron Coalition. Nano: 95B total / ~7B active, runs on single H100/H200, strong efficiency and cyber claims. Flash: 422B total / 24B active, ~40.4 on AA Intelligence Index (near DeepSeek V4.1 Flash, better cost/speed than larger Chinese models). 1M context, multimodal, MXFP4. Available on HF under Mistral Ecosystem Open-Weight 5 (modified MIT). API pricing competitive.
- **Other notables**: Hugging Face SmolSwarm-9B (multi-agent teamwork fine-tune of Qwen3.5-9B, strong math team gains); Param 2 Embedding 1B (BharatGen, multilingual search across 22 Indian languages + English, Apache 2.0); various Qwen4 adapters and local music/TTS models continuing.

### Hugging Face trending (as of Dec 19, 2026)
1. **deepseek-ai/DeepSeek-V4.1-Flash-1214** — clear #1 (high likes ~3.8k+, strong recent downloads, packaging wave of GGUFs/quants)
2. **mistralai/NemoChonk-Nano-95B-A7B-Preview** — rising fast (new major entry)
3. **Qwen/Qwen4-35B-A3B** + uncensored/GGUF/quant variants (unsloth, AtomicChat, ISTA-DASLab, etc.) — dominant local ecosystem
4. **ACE-Music/ACE-Music-V1-Flash** — local text-to-audio
5. **mistralai/NemoChonk-Flash-422B-A24B-Preview**, LoyalAI/loyal-6gb, LTX-2.5, Inkling variants, etc.

## Hugging Face & Ecosystem Updates
- Meta Muse Glimmer 1.5 as major new local agentic open model (consumer hardware friendly, Apache 2.0).
- Mistral NemoChonk family continuing as European efficiency challenge to Chinese open frontier models.
- DeepSeek V4.1 Flash remains the gravity well for downloads and community packaging.
- Decision models, multi-agent fine-tunes (SmolSwarm), embeddings (Param 2), and local music/TTS continue strong activity.
- Day-0/strong support expected for new opens (especially Muse Glimmer) in major inference stacks.

## Research (recent arXiv / HF Papers ~Dec 18-19 focus)
- Agent systems: Controlled single- vs multi-agent comparisons showing tuned single agents often match or beat multi-agent at much lower cost/latency on strong models (Sonnet 5, Gemini Flash). Memory revocation errors in agent systems (content lingering after source revocation). Self-induced livelock in LLM agent harnesses (compaction discarding needed files). Local personal agents (evidence-grounded on-device, trillion-parameter ideas on consumer devices).
- Other: Inference scaling techniques, discrete diffusion, physics-grounded video/world models, on-device KV compression under contention, action model learning for planning.
- HF Daily Papers and arXiv continue high volume on agents, robotics, world models, and efficient local inference.
- Ongoing themes: agent reliability, memory/context management, local/on-device capabilities, verification of AI-generated scientific conjectures.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 19 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (48/96GB slices). Free accounts ~5 minutes/day for Gradio Spaces; can host up to 2 ZeroGPU Spaces (account >30 days + verified). PRO higher quota. Ideal for short high-VRAM demos.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (T4/L4 options, restarts every 4h).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Paperspace limited, Chinese platforms (ModelScope, Baidu AI Studio daily points).
- New/notable: Hostinger hourly pay-as-you-go single Nvidia GPU access (from ~$0.42/hr, no subscription, integrated with hosting dashboard). Various startup GPU grants continue.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Strong/expected support for Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4, Mistral NemoChonk, etc.

**Hosting & tools:**
- Open weights: Muse Glimmer 1.5 (local agentic priority), Mistral NemoChonk, DeepSeek V4.1 Flash + quants, Qwen4 variants, LoyalAI, ACE-Music, embeddings.
- Inference: Transformers / vLLM / llama.cpp / Ollama / Unsloth / muse-inference. HF Spaces + ZeroGPU for free high-end demos.
- Agent tooling: Continued focus on reliable harnesses, evaluation, multi-agent vs single-agent tradeoffs, local agents.

## Trending Themes
- Local agentic open models: Muse Glimmer 1.5 makes strong coding/agent performance practical on consumer hardware (single GPU/Mac) with open weights.
- Efficient open frontier challenge: Mistral NemoChonk (smaller active params, competitive scores, lower cost) vs Chinese open models (DeepSeek, Kimi, Qwen).
- Live multimodal interaction: GPT-Live-1.2 and related full-duplex video/audio models advancing real-time agents.
- Agent infrastructure reliability: Research on single vs multi-agent efficiency, memory revocation, harness livelock, and local personal agents.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos; new hourly GPU options); local inference stacks critical. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
