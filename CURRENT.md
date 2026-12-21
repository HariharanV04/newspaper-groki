# Current AI Briefing

**Last updated:** 2026-12-21

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 18 - Dec 21)
- **Meta Muse Glimmer 1.5** (Dec 18, still highly trending): 30B dense open-weight multimodal model under Apache 2.0. Text/image/video input, text output, 1M-token context. Optimized for local agentic and coding work on a single consumer GPU (e.g. 24GB RTX 4090/5090 with INT4/NVFP4) or 32GB Mac. Leads models under ~50B on Artificial Analysis Intelligence Index v5.1 (~31). Strong agentic coding gains (DeepSWE v1.1 ~74.1 at xhigh, Terminal-Bench ~34.9). Ships with BF16, INT4, NVFP4, GGUF, DFlash-2 drafters. Open `muse-inference` engine (GitHub) + paths in vLLM/SGLang/Transformers/llama.cpp. Available on Hugging Face (`meta-models/Muse-Glimmer-1.5-30B` and collection) and dev.meta.ai. Ideal for privacy-focused local agents. Quantized fits ~22 GiB weights + 1M KV cache.
- **Mistral 5 Nano & Flash (NemoChonk family)** (Dec 17 preview, still trending hard): Open-weight MoE co-pretrained with NVIDIA / Nemotron Coalition. Nano: 95B total / ~6.7-7B active, runs on single H100/H200, strong efficiency. Flash: 422B total / ~24B active, ~40 on AA Index (near DeepSeek V4.1 Flash). 1M context, multimodal (text+image), reasoning effort levels. Mistral Ecosystem Open-Weight 5 (modified MIT). On HF (`mistralai/NemoChonk-Nano-95B-A7B-Preview`, Flash equivalent). Competitive API pricing ($0.105/$0.30 Nano, $0.21/$0.60 Flash per M).
- **NVIDIA Nemotron-Labs Cascade-3-30B-A3B** (Dec 18): Open 30B MoE (~3B active) hybrid (Mamba + MoE + attention). Trained on nearly 1M agentic coding environments with Cascade RL + multi-domain on-policy distillation. Strong on Terminal-Bench 2.1 (~85.3, near Qwen4), SWE Verified (~75.7), CyberGym. 1M context. OpenMDW 1.1. On HF (`nvidia/Nemotron-Labs-Cascade-3-30B-A3B`). Single H100 feasible for inference.
- **Prime Intellect INTELLECT-4** (Dec 18-19): 284B MoE (13B active), 1M context, MIT license. Post-trained from DeepSeek-V4-Flash-Base as native recursive language model for long-horizon agentic work (persistent Python kernel, tool calls from code, sub-agents, context compaction). Full open stack (prime-rl, verifiers, Prime Agent). On HF, OpenRouter (~$0.10/$0.40 per M), Prime Agent free. Beats same-base DeepSeek on many agentic benchmarks (vendor numbers).
- **Hugging Face SmolSwarm-9B** (Dec 17-19): Self-distilled 9B (from Qwen3.5-9B) for multi-agent collaboration via shared message board (no orchestrator). 4 agents score ~76% on AoPS Bench (vs ~67-70% base or matching 16 untrained agents at ~5x fewer tokens). FineSwarms-Math dataset + code open (Apache 2.0). On HF (`HuggingFaceSwarms/SmolSwarm-9B`).
- **Google Gemini Helium** (Dec 18): Midrange model succeeding Hydrogen. Strong AutomationBench (~52-55%), high-volume coding/subagents, 1M context, competitive pricing (~$1.50/$7.50 per M). Lower output token usage.
- **OpenAI GPT-Live-1.2** (Dec 18): Full-duplex live video + audio. Default for ChatGPT voice; better noisy/multi-speaker, simultaneous listen/speak/see + screen sharing. API available.
- **Other notables**: LoyalAI loyal-6gb (ternary ~27B in ~6GB file), Apple FLiTo (image-to-3D), ACE-Music-V1-Flash, various Qwen4/DeepSeek quants and community GGUFs continuing; Relic-Y2K-20B (knowledge cutoff 1999).

### Hugging Face trending (as of Dec 21, 2026)
1. **deepseek-ai/DeepSeek-V4.1-Flash-1214** — still #1 (high likes/downloads, strong GGUF packaging wave)
2. **mistralai/NemoChonk-Nano-95B-A7B-Preview** — rising fast
3. **Qwen/Qwen4-35B-A3B** + uncensored/GGUF/quant variants (unsloth, AtomicChat, etc.)
4. **meta-models/Muse-Glimmer-1.5-30B** and related GGUF packs
5. **mistralai/NemoChonk-Flash-422B-A24B-Preview**
6. apple/FLiTo, LoyalAI/loyal-6gb, nvidia/Nemotron-Labs-Cascade-3, ACE-Music, etc.

## Hugging Face & Ecosystem Updates
- Meta Muse Glimmer 1.5 as major new local agentic open model (consumer hardware friendly, Apache 2.0, muse-inference).
- Mistral NemoChonk family as European efficiency challenge to Chinese open frontier models.
- NVIDIA Cascade-3 for specialized agentic coding (low active params).
- Prime Intellect INTELLECT-4 with full open post-training stack for long-horizon agents.
- DeepSeek V4.1 Flash remains the gravity well for downloads and community packaging.
- Multi-agent self-distillation (SmolSwarm) and decision/coding specialists continue strong.

## Research (recent arXiv / HF Papers ~Dec 19-21 focus)
- Agent systems: SmolSwarm self-distillation shows trained collaboration beats brute-force more agents on math (token efficiency). Continued single vs multi-agent cost/accuracy tradeoffs. DiME distilled external memory for biomedical agents (85.6% on BioMysteryBench without weight updates or labels).
- Trending papers: AASIST4 (large-scale speech deepfake detection across foundation models/data/benchmarks); ARC-AGI-3D (task execution from abstract goals in 3D environments); ESPA (efficient/secure personal assistants powered by trillion-parameter models on consumer devices).
- Other: Agent collusion risks in multi-agent games (cartels form without instruction); generative EHR foundation models for patient trajectories; efficient LLM serving surveys; counterfactual scientific reasoning benchmarks (COSMOS); priced guidance for research idea generation.
- Ongoing themes: agent reliability and efficiency (memory, harnesses, single vs multi), local/on-device capabilities, verification of AI science, multi-agent coordination.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 21 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (48/96GB slices). Free accounts ~5 minutes/day for Gradio Spaces; can host up to 2 ZeroGPU Spaces (account >30 days + verified). PRO higher quota. Ideal for short high-VRAM demos.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (T4/L4 options).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Daytona/E2B sandbox credits, Chinese platforms (ModelScope, Baidu).
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs, muse-inference. Strong/expected support for Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4, Mistral NemoChonk, Nemotron Cascade, INTELLECT-4, etc.

**Hosting & tools:**
- Open weights priority: Muse Glimmer 1.5 (local agentic), Mistral NemoChonk, NVIDIA Cascade-3, INTELLECT-4, DeepSeek V4.1 Flash + quants, Qwen4 variants, SmolSwarm.
- Inference: Transformers / vLLM / llama.cpp / Ollama / Unsloth / muse-inference. HF Spaces + ZeroGPU for free high-end demos.
- Agent tooling: Continued focus on reliable harnesses, evaluation, multi-agent collaboration (SmolSwarm), recursive/long-horizon agents (INTELLECT-4 / Prime Agent).

## Trending Themes
- Local agentic open models: Muse Glimmer 1.5 makes strong coding/agent performance practical on consumer hardware (single GPU/Mac) with open weights and 1M context.
- Efficient open frontier challenge: Mistral NemoChonk (smaller active params, competitive scores) and NVIDIA Cascade-3 (3B active coding specialist) vs Chinese open models (DeepSeek, Qwen).
- Long-horizon / recursive agents: INTELLECT-4 and related harnesses with context compaction and sub-agents.
- Multi-agent efficiency: Self-distillation for collaboration (SmolSwarm) shows fewer trained agents can match more untrained ones at lower token cost.
- Live multimodal interaction: GPT-Live-1.2 advancing real-time agents.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
