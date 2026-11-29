# Current AI Briefing

**Last updated:** 2026-11-29

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Nov 28-29)
- **Ant Group / inclusionAI LingSante-3.1-flash**: Open-weight medical MoE (560B total / ~25B active per token, 1M context, MIT license). Built on Ling-3.1-flash base. Strong vendor-reported results on HealthBench Professional (65.72), EHR-Complex, BrowseComp, and medical agent tasks. Companion air-VL multimodal variant. On HF with day-0 SGLang/vLLM support. Research tool, not a medical device.
- **Liquid AI d1.3-ultra**: Decision-focused model ranking #1 (tied) on Artificial Analysis Decision Index v2.1 (~76). Improved policy-following, extraction from images/audio, ranking options. Available in Liquid console. Low cost (~$0.042/M input).
- **Sber GigaChat 4**: Continues gaining attention — 708B total / 41B active MoE (MIT, 1M context, instant + reasoning modes) and 37B variant. Open weights on HF.
- **NVIDIA Nemotron-Labs-Image-30B-A3B**: Autoregressive "Pixel as Code" image model (30B/3B active) still climbing HF trending. Non-commercial research. Strong GenEval/LongTextBench vendor scores.
- **prism-ml Ternary-Bonsai-2.5-27B-GGUF**: Ternary quantization of Qwen3.8-27B (~5.9GB at 1.76 bits/weight). Climbed to top 3 on HF trending. Near full-precision tool-calling performance. Apache 2.0, excellent for local agents via llama.cpp/MLX.
- **Thinking Machines Inkling 2 Mini**: Remains #1 on HF trending (and GGUF variants high). Open Apache looped MoE (~26.4B/5.4B active), multimodal, local-friendly. Massive download counts on Unsloth GGUFs.
- Other activity: Lightricks LTX-2.5 (multishot/video), inclusionAI Ling-3.2-air (MIT multimodal MoE), various Inkling quant/abliterated variants, Baidu ERNIE-5.5-Flash-Preview.

### Hugging Face trending (as of Nov 29)
1. thinkingmachines/Inkling-2-Mini
2. unsloth/Inkling-2-Mini-GGUF (millions of downloads)
3. prism-ml/Ternary-Bonsai-2.5-27B-GGUF (rising)
4. SulphurAI/Sulphur-3
5. AtomicChat/Inkling-2-Mini-Uncensored-GGUF
6. inworld/voice-isolator
7. Lightricks/LTX-2.5
8. llamaindex/OCRia-nano-1
9. ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF
10. nvidia/Nemotron-Labs-Image-30B-A3B

Strong continued activity on efficient local/quantized models (Inkling variants + ternary Bonsai), image/video generation, and specialized open models (medical, audio).

## Hugging Face & Ecosystem Updates
- HF Blog recent: Trainium3 experiments running LTX-2.5 video generation; Nemotron Parse 3.5 document extraction; multi-agent and efficiency topics.
- Day-0/strong support continues for new open models across Transformers, vLLM, SGLang, Unsloth, llama.cpp, MLX.
- Local/edge accessibility accelerating with ternary/quantized efficient models and GGUF dominance. Inkling Mini and Ternary Bonsai practical on consumer hardware / single high-end GPUs.

## Research (recent arXiv / HF Papers ~Nov 28-29 focus)
- **Stable Gated DeltaNet-2**: Understanding and Mitigating Recurrent State Instability — still #1 on HF Daily Papers. Symmetric erasure and decay-regulated writing stabilize recurrent states for long-context efficiency.
- **OS-Omni**: Benchmarking Generalist Computer-Using Agents on Long-Horizon Workflows Across Platforms (Windows, Ubuntu, macOS, iOS, Android, Web). Best agents trail humans significantly on complex cross-platform tasks.
- **Google Cogentic (Gemini 4)**: AI agent system posted six mathematics papers (factoring bound L[1/3], discrete logs, Nash equilibrium, graph reconstruction, etc.) with minimal human interaction — formalized proofs planned. Highlights AI-assisted mathematical research.
- Other: Solve Vision with Code (coding agents as stronger visual reasoners), medical multimodal scaling, agent memory frameworks, coding agent over-editing studies.
- Broader themes: Agent benchmarks and computer-use, recurrent/linear attention fixes, medical VLMs, visual generation, AI for science.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Nov 29 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments/fine-tuning. Phone verification. No card.
- Google Colab free: T4 when available, session/quota limits (not guaranteed).
- Hugging Face ZeroGPU: Short daily shared high-end GPU minutes (5 min free) for Gradio Spaces (PRO much more). Demo-oriented.
- Modal: $30 free credits/month on Starter.
- Lightning AI: Free credits / studios (up to ~50 GPU hours).
- E2B sandboxes: One-time $100 usage credits on Hobby (no card).
- Cloudflare Workers AI, Groq free tier, Google AI Studio (Gemini free tier), OpenRouter free models, NVIDIA NIM free endpoints, ModelScope, Paperspace Gradient.
- Fireworks AI: Free training of Muse Glimmer 30B (SFT/DPO/RL) through Nov 30.
- Startup/student programs: Thunder Compute $20, Anyscale $100 signup, various GPU credits (GMI Cloud, Runpod, Lambda for YC, NVIDIA Inception, Vast.ai match, Modal for Startups).
- Local: llama.cpp, Unsloth GGUFs (Inkling, Bonsai ternary, Qwen), MLX. Strong options for consumer hardware.

**Hosting & tools:**
- Open weights gaining: LingSante medical, GigaChat 4, Nemotron Image, Ternary Bonsai, Ling-3.2-air, Inkling Mini, Ming-Image.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Devin, Google Antigravity, Cline remain dominant. Multi-agent frameworks advancing. Hermes Agent updates.
- Inference: Strong support for new open models. Unsloth for local fine-tuning. TRL for distillation/SFT.

## Trending Themes
- Efficient open local models: Ternary quantization (Bonsai ~6GB climbing hard), looped MoEs (Inkling Mini still dominant on HF), GGUF dominance for consumer hardware.
- Specialized open models under permissive licenses (LingSante medical MIT 560B MoE, GigaChat 4).
- Autoregressive / agentic image and video generation (Nemotron Pixel-as-Code, LTX-2.5).
- Agent benchmarks and computer-use (OS-Omni, long-horizon workflows).
- Recurrent/linear attention improvements (DeltaNet-2) for long context efficiency.
- AI-assisted mathematical research (Cogentic papers).
- Free/low-cost compute stable (Kaggle primary); local stacks remain key for privacy and cost. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
