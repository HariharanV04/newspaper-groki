# Current AI Briefing

**Last updated:** 2026-12-11

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 10 - Dec 11)
- **Zyphra ZAYA1.5-8B-Diffusion**: Apache 2.0 self-speculative diffusion LM. 8.8B total / 1.3B active. 61.1% SWE-bench Verified (level with much larger models); 49.5% average across 16 evals. Up to 2.1× faster decoding; sustains >25k tokens/sec on one B200. Day-0 vLLM. Local + subagent friendly. Released Dec 10 on HF.
- **Theta** (WeightSpace Labs): First foundation model of neural-network weights. 3B transformer autoencoder trained on 50k curated open models from HF. Tokenizes weights (256-weight chunks) → 128-dim latent; 2× compression. Reconstructs unseen ResNet-18 / ViT-S / small GPT-2-style models (up to ~94% ImageNet top-1 after refinement). Smaller 200M/1B variants. Code + data on HF/GitHub.
- **Liquid AI LFM3**: Six open 2B-class multimodal models from one ~1.7B backbone (gated short convolutions + sliding-window/global attention). Covers text/tools/agents, vision, speech, joint audio-visual, classification. Text model 49.4 avg on 29 benches (beats Qwen3.5-9B despite 5× smaller). LiquidCodec speech decode 87× realtime on one CPU thread. Edge-optimized (phones, laptops, robots). GGUF/MLX/ONNX/FP8/NVFP4 on HF collection.
- **Nanbeige4.3-3B** (Nanbeige LLM Lab / BOSS Zhipin): Apache 2.0 dense 3B looped transformer, 524k context. Top open-weight under 20B on Artificial Analysis Intelligence Index (score 15). High self-reported coding/reasoning (SWE-bench Pro 67.85%, AIME 2026 95.08%, GPQA Diamond 89.4%, Terminal-Bench 2.1 68.57%). Non-thinking mode for lower latency. On HF Dec 10.
- **Kakao Kanana-2-o-1.3b**: On-device omnimodal (text + image + audio) 1.3B. Strong Korean multimodal scores (image 74.1, audio 65.6 in internal evals). Commercial-friendly Kanana Open License. 4-bit quantized + draft model variants. Released Dec 11 on HF.
- **FreeGround** (Amazon / CMU / MIT): Multimodal model grounds free-space language queries into continuous 3D Gaussian mixture densities over multi-view scenes. 65.9% at JSD ≤0.6 (+22 pts over GPT-6 Astra with tools). New SOTA among RGB-only on ScanRefer (63.5). Qwen3-VL 2B/4B backbone. Paper + data pipeline on HF Dec 10.
- **Google Gemini Transcribe Live 1 + Transcribe 1**: Real-time streaming transcription (88 languages, noisy 8 kHz phone audio) and long-form batch (up to 8-hour recordings, word-level timestamps, up to 8-speaker separation). API pricing lower than prior 3.5 models.
- Ongoing strong: Qwen4-35B-A3B continues clear #1 on HF trending with massive GGUF/FP8/uncensored activity. MiniMax notes on frontier cryptography capabilities (restricted public version). SKT lightweight A.X K2 optimizations (expert pruning, faster first-response).

### Hugging Face trending (as of Dec 11, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1 with high velocity
2. unsloth/Qwen4-35B-A3B-GGUF and other quantized variants (AtomicChat uncensored, ISTA-DASLab GSQ, FP8, etc.)
3. baidu/Unlimited-SVG
4. CohereLabs/cohere-transcribe-2.0
5. ideogram-ai/Ideogram-4.6-dev (rising)
6. Amazon-FMR/Ergo
7. Nanbeige/Nanbeige4.3-3B (newly rising into top 10)
(Strong Qwen4 dominance continues; quantized and agentic variants drive downloads. Nanbeige and edge multimodal gaining attention.)

Chinese labs + efficient multimodal/quantized models continue to lead trending. Day-0 inference support excellent for new opens.

## Hugging Face & Ecosystem Updates
- New open releases: ZAYA1.5 diffusion, Theta weight-space model, LFM3 edge multimodal family, Nanbeige4.3-3B, Kanana omni, FreeGround 3D grounding paper.
- Qwen4-35B-A3B and variants continue to dominate trending and downloads.
- Strong day-0 support in vLLM, SGLang, Transformers, llama.cpp, Ollama for recent opens.
- Continued activity around scientific embeddings, ASR (Transcribe 2), and robotics/world-action models.

## Research (recent arXiv / HF Papers ~Dec 10-11 focus)
- FreeGround: Continuous 3D free-space grounding with large gains over GPT-6 tools.
- ZAYA technical details on self-speculative diffusion decoding.
- Theta: Weight-space foundation modeling and compression/reconstruction of neural nets.
- LFM3 technical report on efficient multimodal backbone and edge variants.
- Nanbeige4.3 on-policy distillation for compact strong agents.
- Ongoing: Mini-Frontier-Lab (can agents automate AI research and train models from scratch?), agentic search/video editing, weight-space editing, 3D reconstruction, scientific agent red-teaming, coding agents, non-AR generation.
- HF Daily Papers activity high on agentic systems, diffusion, and multimodal grounding.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 11 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell. Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Paperspace limited, SageMaker Studio Lab limited.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for Qwen4-35B-A3B, ZAYA, Nanbeige, LFM3, Kanana, Transcribe 2, etc.

**Hosting & tools:**
- Open weights: Qwen4 family, Nanbeige4.3, LFM3, ZAYA, Theta, Kanana, Kairos 3.2, SPECTER3, Transcribe 2, Ergo, etc.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Cline, Freehand (minimal), multi-agent frameworks.

## Trending Themes
- Efficient open small/medium models punching above weight class: diffusion (ZAYA), looped transformers (Nanbeige), edge multimodal families (LFM3), on-device omni (Kanana).
- Weight-space foundation models: Theta as a new modality for understanding/generating neural nets.
- Continued Qwen4-35B-A3B dominance on HF trending and local deployment.
- 3D grounding and free-space understanding (FreeGround) advancing beyond object detection.
- Robotics/world-action and physical AI remain active (Kairos, LFM edge).
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical.
- Always independently verify benchmarks, licenses (esp. NC for some research models), VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
