# Current AI Briefing

**Last updated:** 2026-12-17

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 16 - Dec 17)
- **Google Gemini Titanium**: Specialized frontier cybersecurity model. Reported to help researchers discover >100 previously unknown critical vulnerabilities in widely used software in 48 hours (including Chrome codebase and Wiz cloud findings). Strong on CWE-Bench, WebExploitBench, reverse-engineering. Gated access via Fairwind Beacon tier (approved partners, critical infrastructure, red teams, research). Part of Gemini 4 family expansion.
- **Google Gemini Live 1 & Gemini Live Duplex 1**: Full-duplex voice models. Duplex 1 (first full-duplex) can see/listen/speak concurrently and interject mid-sentence (#1 on Artificial Analysis Speech-to-Speech Index). Live 1 is production engine for voice agents (70+ languages, 2000+ voices, multi-step tool calls). Available in Google AI Studio and Live Interactions API.
- **InternLM Sage-Decision-1.5**: Five multimodal structured-decision checkpoints (0.8B–27B) fine-tuned from Qwen3.5 / Qwen3.8 bases. Apache-2.0. Takes shared state + named question schema + optional images; returns calibrated probabilities in one forward pass (no generation). Strong on Public Decision Index (27B: 73.76 text / 79.35 vision). 27B needs multi-GPU; smaller fits consumer cards.
- **LoyalAI/loyal-6gb**: First ternary checkpoint of a Qwen3.8-27B personal-assistant build. Apache-2.0 (LoyalAI recipe, not Qwen-org). Almost all weights -1/0/+1. GGUF ~6.16 GB (TQ1_0 decoder + selective higher quants). Thinking + tool calls, 262K context. Note: not stock llama.cpp compatible.
- **Sabi-Noema-1.5**: 27B (Qwen3.8-27B base) that loops its 32 middle layers (LoopRes) for extra reasoning/tool-use depth without new weights. Apache 2.0, 262K context. Terminal-Bench 2.1: 76.0% (vs base 73.0%); hallucination rate halved (15.1% vs 30.4%). Aimed at local/neuro-AI use.
- **Perplexity Hydra 1 Flash**: 321B MoE (8 of 288 experts active) post-trained from GLM-5.3-Flash with pure RL for single- and multi-agent web research. FP8-GPTQ, MIT license. Open weights.
- **Baidu Unlimited SVG**: 3B MoE (0.5B active) image-to-SVG model. Authors’ Unlimited SVG Bench: 68.6 (beats Claude Opus 5.5 / Qwen4 Max on their set; trails GPT-6.2 Astra / Gemini 4 Carbon). Training uses rendering verification + positive-negative feedback + RL.
- **LangChain raven-1**: Trajectory model that reads entire agent runs (messages + tool calls, up to 5M tokens) and answers yes/no, multiple-choice, or score questions in one pass while pointing to exact evidence. Claims ~90% of Opus 5.5 accuracy at 450x lower cost. Free at launch in LangSmith / OpenRouter / Vercel AI Gateway through end of 2026.
- **Alibaba HappyOyster 1.5**: Interactive world model. Continuous 720p video + synced audio for >3 min; real-time text control of scenes/characters/story (response ~1s). Spatial/temporal memory for consistency. Modes for exploration, directing, character interaction.
- **Sage-Evolve-35B-A3B** (on Qwen3.5-35B-A3B): Open-source self-evolving post-training framework + model. Scores 97.78 on RULER 128K, 95.84 on MRCR v2 @ 256K. 24 autonomous iterations drove large gains (IFBench +40, MRCR +83, LiveCodeBench Pro +31).
- **Hugging Face tokenizers 1.0**: Up to 50x faster than 0.23 while preserving token IDs (99.99%). SIMD pre-tokenizer, word cache, perfect hashing. Python/Rust/JS. Migration guide available.
- Ongoing: DeepSeek-V4.1-Flash-1214 still #1 HF trending (MIT, 1M ctx, strong agent/coding). NVIDIA Nemotron 3.5 Decision (8B open probability decision model, ~18 ms on RTX PRO 6000) continues strong. Qwen4-35B-A3B and uncensored/GGUF variants remain high.

### Hugging Face trending (as of Dec 17, 2026)
1. **deepseek-ai/DeepSeek-V4.1-Flash-1214** — clear #1 (high likes/downloads, packaging wave)
2. **Qwen/Qwen4-35B-A3B** + uncensored/GGUF/quant variants (AtomicChat, unsloth, etc.)
3. LoyalAI/loyal-6gb (new ternary), various DeepSeek uncensored/quant packs, Ideogram / music / specialized models

## Hugging Face & Ecosystem Updates
- Decision-model category expands: Sage-Decision-1.5, Nemotron 3.5 Decision, Gemini Decision 2, plus prior Clef 2.
- Efficient open releases: ternary 6 GB 27B assistant, LoopRes 27B, tiny Phonon TTS, Unlimited SVG MoE.
- Agent tooling: raven-1 long-trajectory evaluator, HarnessAgent v2 (durable execution), tokenizers 1.0.
- World models: HappyOyster 1.5 interactive generation.
- Specialized: Gemini Titanium (cyber, gated), Gemini Live Duplex (voice).
- Day-0/strong support expected for new opens in vLLM, llama.cpp, Unsloth where compatible.

## Research (recent arXiv / HF Papers ~Dec 16-17 focus)
- **Theta**: Foundation model of neural networks. Transformer autoencoders (200M–3B) pretrained on 170B weight tokens from 50k open models. Compresses arbitrary network weights 2× into a smooth latent and decodes back to functional weights.
- **360°-JEPA**: Cheap adapter over frozen DINOv3 for 360° panoramic geometry/semantics via latent prediction (no weight changes at inference).
- **HiDream Video** series and related world/action models continue high upvotes.
- **OpenResearch Intelligence Index** (alphaXiv): Composite of science tasks, post-training ability, and literature relevancy. Pareto frontier currently DeepSeek V4.1 Flash (cheap), GPT-6.1 Sol, Opus 5.5.
- Other activity: agent harnesses, recursive MAS, physical/causal video intelligence, multi-agent zero-trust cyber frameworks.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 17 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (48/96GB slices). Free accounts ~5 minutes/day for Gradio Spaces; can host up to 2 ZeroGPU Spaces (account >30 days + verified). PRO ~40 min. Ideal for short high-VRAM demos.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (T4/L4 options, restarts every 4h).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Paperspace limited, Chinese platforms (ModelScope A10 one-time, Baidu AI Studio daily points).
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Strong support for DeepSeek V4.1 Flash, Qwen4, new ternary/LoopRes models (check compatibility for ternary).

**Hosting & tools:**
- Open weights: DeepSeek V4.1 Flash + quants, Sage-Decision, loyal-6gb, Sabi-Noema, Unlimited SVG, Phonon TTS, Hydra 1 Flash, etc.
- Inference: Transformers / vLLM / llama.cpp / Ollama / Unsloth. HF Spaces + ZeroGPU for free high-end demos.
- Agent/eval: raven-1, HarnessAgent v2, free Gemini Agent, Claude Code, etc.
- Decision models: Nemotron 3.5 Decision, Sage-Decision-1.5, Gemini Decision 2 — for structured routing/safety.

## Trending Themes
- Decision models for agents: Probabilistic scoring (not generation) for fast/cheap routing, safety, and tool choice. Multiple open and frontier entries.
- Efficient open large models: Ternary 6 GB 27B, LoopRes reuse of layers, strong DeepSeek/Qwen4 packaging for local dual-GPU.
- Specialized frontier models: Gemini Titanium (cybersecurity, gated), Gemini Live Duplex (full-duplex voice), world models (HappyOyster).
- Agent infrastructure: Long-context trajectory evaluators, durable harnesses, self-evolving post-training frameworks.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
