# Current AI Briefing

**Last updated:** 2026-12-27

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 25 – Dec 27)
- **OpenMOSS ETA-RL-27B** (open weights Dec 26): 27B multimodal robot agent fine-tuned from Qwen3.8-27B purely via end-to-end reinforcement learning from verifiable rewards (RLVR), zero human demonstrations. Hybrid architecture (48 GDN linear-attention + 16 full-attention layers), 262k context. Reads multi-view RGB/RGB-D + robot state; issues commands via Clean MCP inside open coding harnesses (pi, codex, kimi_code, opencode, deepseek_harness). Full BF16 checkpoint (~55 GB, 8 shards) under Apache 2.0 on HF. Maker-reported: 79.27% success on Full-Bench (438 tasks / 2,190 episodes); 76.00% on OOD VLABench (vs 23.89% base). Companion DSpine draft model for speculative decoding. Strong sim-to-real claims in related materials (e.g. zero-shot Franka transfer). Practical open embodied agent advance.
- **Japan NII LLM-jp-4.2-8b-thinking** (Dec 25): Dense ~8.59B (32 layers, 65k context) from same pretrained base as LLM-jp-4.1 8B. Expanded SFT (~35B tokens) + DPO + first RL stages (math, programming, bug-fixing). Five-area average score rises 55.45 → 67.14, surpassing the prior 33B model (65.16) and roughly matching Qwen3.5-9B. Apache 2.0. FP8, GGUF (Q4_K_M ~5.5 GB), and EAGLE3 draft available. Strong Japanese + English/coding focus; portions of post-training data released.
- **inclusionAI / Ant Group Ling-3.3-flash** (open ~Dec 24-26, continued coverage): Native multimodal MoE, 560B total / 25B active (same scale as Ling-3.2-flash). MIT license. 1M-token context, text + image + video. AA Intelligence Index 41 (up from 30), second among large open models; science scores roughly doubled (e.g. Terminal-Bench-Science 19.1% → 39.0%); hallucination rate 34.7% → 20.8%. Throughput gains up to 2.75	imes in long-context tests via architecture + engine optimizations. Day-0 SGLang/vLLM cookbooks. Needs multi-GPU (e.g. 8× H200-class) for self-host; served cheaply via DeepInfra (~$0.30/M input). Major permissive open multimodal drop.
- **Continuing strong**: Tencent Hy4.1-flash (220B/~12B-active multimodal MoE, 1M context, strong OSWorld, INT4 + day-0 engines); Fermion Neutrino-2 (~4.8 GB extreme compression of 26.4B looped model, runs on 16 GB M5 Air); Z.ai GLM-5.4 Loop Transformer flagship (~754B); Muse-Glimmer-1.5-30B local agentic (Apache 2.0, 1M+ context); DeepSeek-V4.1-Flash-1214; Qwen4-35B-A3B; NemoChonk Nano. Liquid AI LFM3 edge multimodal family (2B-class) and ISTA DASLab high-accuracy quant packs also noted.

### Hugging Face trending (as of Dec 27, 2026)
Top: meta-models/Muse-Glimmer-1.5-30B (#1), zai-org/GLM-5.4 (#2, rising), mistralai/NemoChonk-Nano-95B-A7B-Preview (#3), Qwen/Qwen4-35B-A3B (#4), deepseek-ai/DeepSeek-V4.1-Flash-1214 (#5). Strong GGUF/uncensored quant activity for Muse Glimmer and others. Neutrino-2, Ling-3.3-flash, Hy4.1-flash, and Nemotron Cascade variants climbing or holding attention. Ling-3.3-flash and ETA-RL-27B gaining post-release traction.

## Hugging Face & Ecosystem Updates
- Wave of high-quality open multimodal MoEs and embodied agents from Chinese labs (Ling-3.3-flash MIT, Hy4.1-flash, ETA-RL-27B Apache, GLM-5.4 Loop). Strong day-0 inference support and extreme compression examples.
- Extreme local practicality: Neutrino-2 ~4.8 GB for looped 26B; Muse Glimmer 30B quant packs and 720K-context demos on consumer GPUs; LLM-jp-4.2 4-bit GGUF ~5.5 GB.
- HF blog notes: CPU-first / backprop-free training challenges (data quality focus), Indic speech data pipelines, practical 1B text-to-image training recipes on 8 GPUs, draft trees for edge decoding (Liquid DFlash2), provenance issues with code-rendered video.
- vLLM 0.36.0 adds broader MoE support (including Qwen4) and Anthropic-compatible endpoints.

## Research (recent arXiv / HF Papers ~Dec 25-27 focus)
- Top HF Daily Papers: RSIBench (can AI agents improve their own harnesses? — models rewrite prompts/tools/memory while weights frozen; average positive gains, Claude leading; 181+ upvotes), 3DGameAgentBench (coding agents under changing game requirements), ReSink (recurrent state vs attention sinks in hybrid LLMs), Omni-Agent (any-modality agents).
- DeepMind MultiVerse: Tool-use benchmark simulating 35 everyday services (809 tools). Best agent (GPT-6 Astra + OpenHands) ~70% success; strongest open (Kimi K3) ~52%. Key failure mode: agents often skip asking the user for private info, tanking success.
- CMU FlashCUA: Open Apache-2.0 serving stack turns off-the-shelf VLMs into ~100 ms real-time computer-use agents (screenshot-to-action). Qwen4-35B-A3B on single B300 ~100 ms/turn; faster than some closed systems on Aim Trainer.
- LLaVA-OneVision-2.5: Codec-native full-frame-rate streaming video understanding (4B/9B); spends visual budget on changing regions via bitstream.
- Other: OpenMOSS ETA-RL details (sim RLVR for robotics), MoRA-World neural simulator (prior 18%→66% real-robot gains), KV-cache efficiency (e.g. shared cross-layer 2KB tokens), agent self-improvement of harnesses, sim-to-real robotics.
- Themes: agent self-improvement of scaffolds, embodied RL without demos, real-time computer-use, streaming multimodal, long-context efficiency, Japanese/open research models.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 27 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota for training/experiments.
- Google Colab free: T4 when available (up to ~12 h, not guaranteed).
- Hugging Face ZeroGPU: Short shared Blackwell slices (~5 min/day free for Gradio demos; free accounts host limited ZeroGPU Spaces).
- Modal: $30 free compute credits/month on Starter.
- NVIDIA NIM free endpoints, Google AI Studio (Gemini free tiers), Groq free tier, OpenRouter free routes, Cloudflare Workers AI (10k Neurons/day) — all still available and useful.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama, muse-inference, etc. remain excellent. New large opens (Ling-3.3, Hy4.1, GLM-5.4, ETA-RL) need multi-GPU; smaller/compressed ones (Neutrino-2, LLM-jp-4.2 4-bit, Muse Glimmer quant) practical on consumer hardware / Macs.

**Hosting & tools:**
- Priority open weights: Ling-3.3-flash (MIT large MoE), ETA-RL-27B (robotics RL agent), Hy4.1-flash (agentic), GLM-5.4 (Loop), Neutrino-2 (tiny local), LLM-jp-4.2 (Japanese reasoning), Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4, NemoChonk.
- Agent tooling: Continued focus on harness self-improvement (RSIBench), memory systems, computer-use agents (FlashCUA), robotics simulators + Clean MCP interfaces.
- Free LLM APIs and coding agents: Multiple free routes on OpenRouter/OpenCode for models like DeepSeek V4.1 Flash, Nemotron variants, etc.

## Trending Themes
- Christmas / Boxing Day open-weight flood from Chinese labs: high-quality multimodal MoEs under permissive licenses (Ling-3.3 MIT) alongside embodied RL agents (ETA-RL-27B Apache), Loop architectures (GLM-5.4), and extreme compression (Neutrino-2).
- Pure simulation RL for robotics without human demos (ETA-RL 11%→79% on broad tasks, strong OOD).
- Agent self-improvement of their own scaffolds/harnesses (RSIBench positive across models).
- Practical local inference: 30B-class + compressed 8B/26B models on consumer GPUs/Macs; large models for multi-GPU or API.
- Real-time computer-use and streaming multimodal (FlashCUA, LLaVA-OneVision-2.5).
- Stable free compute options continue to support developer experimentation. Japanese open research models advancing via post-training.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use. Security of agent skills and third-party tools requires diligence.*
