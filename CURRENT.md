# Current AI Briefing

**Last updated:** 2026-12-16

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 15 - Dec 16)
- **DeepSeek-V4.1-Flash-1214**: Continues as the gravity well / #1 trending on HF. MIT-licensed open weights, ~763B total params, 1M-token context. Major gains reported on Terminal-Bench 4.1 (to 61.1 from prior), SWE-sweep, OSWorld. Strong packaging: Unsloth Dynamic 3.0 GGUF ladder; diffbot EXL3 3bpw build (measured ~1M token prefill in 91.7s on dual RTX PRO 6000, experts pinned in host RAM). Still dominating downloads and community attention.
- **NVIDIA Nemotron 3.5 Decision (8B)**: Open decision model (not text gen). Takes state + question + options, returns calibrated probabilities for each. Fast mode single-pass for multiple questions. Median ~18ms latency on RTX PRO 6000 (lowest in class on Decision Index). OpenMDW 1.1 license. Available on HF (NVFP4/BF16), OpenRouter, NVIDIA NIM, vLLM, etc. Aimed at agent routing/safety checks.
- **Google Gemini Decision 2**: Frontier decision model (probabilities, multimodal inputs). Live in Gemini Decisions API / AI Studio (~$0.10/1M input, $0 output). Companion to free Gemini Agent rollout.
- **Google Lyria 4**: New music model. Plans song (tempo, instruments, sections, lyrics) first; supports editing single parts while preserving the rest. 48kHz tracks up to 5 min. Rolling out in Flow Music, Gemini API, AI Studio, YouTube Shorts Dream Track.
- **Kreflux-Reward-9B**: Scalar reward model based on Qwen3.5-9B (vision stripped). Apache-2.0, ~7.94B params, single forward-pass scoring. Strong on RewardBench 2 (Factuality +11.79, Safety gains). Runs on single 24GB card.
- **SLM4ALL-v1**: 135M open-weights model optimized for fast local/edge inference (Llama-compatible).
- **Phonon TTS family** (Gradium): Tiny open English TTS (4.5M/6.8M/13M). 4.5M is 11.5MB, runs real-time on Raspberry Pi 5 core; 13M lower WER than prior larger models. Aimed at microcontrollers/edge.
- **Diffusers.js**: HF open-source library for running diffusion models (image/video/music) in browser via WebGPU. Supports Qwen-Image, FLUX.3 Klein, Wan, ACE-Step etc. from Hub. No server needed.
- **Mistral Crashstral**: Physics model for vehicle crash simulation (predicts frontal impact deformation/trajectories). Trained on 40k sims; transfers across vehicles/meshes; needs far fewer sims for adaptation.
- Ongoing: Qwen4-35B-A3B and uncensored/GGUF variants remain high in HF trending (often #2). Ideogram-4.6-dev, ACE-Music-V1-Flash, Nanbeige4.3-3B active. DeepSeek packaging (GGUF/EXL3) driving local runs.

### Hugging Face trending (as of Dec 16, 2026)
1. **deepseek-ai/DeepSeek-V4.1-Flash-1214** — clear #1 (image-text-to-text, high likes/downloads)
2. **Qwen/Qwen4-35B-A3B** (and uncensored/GGUF/quant variants: AtomicChat, ISTA-DASLab, unsloth, etc.)
3. ideogram-ai/Ideogram-4.6-dev (+ Comfy), ACE-Music-V1-Flash, Nanbeige4.3-3B, SteelmanLabs/Dexter-1-0.8B
(DeepSeek V4.1 Flash has taken the top spot; strong continued Qwen4 activity + specialized image/audio/robotics models.)

## Hugging Face & Ecosystem Updates
- DeepSeek V4.1 Flash packaging wave (Unsloth GGUF, EXL3 for dual high-VRAM cards with CPU offload).
- Decision model category heating up: NVIDIA Nemotron 3.5 Decision, Google Gemini Decision 2, plus prior Clef 2 / others.
- Browser-native diffusion (Diffusers.js) and tiny TTS (Phonon).
- Reward models and edge SLMs continuing.
- Day-0/strong support expected for new opens in vLLM, llama.cpp, Unsloth.
- HF Hub continues high model volume (millions of derivatives).

## Research (recent arXiv / HF Papers ~Dec 15-16 focus)
- **OpenPhysics-Bench** (arXiv:2612.18501, HF Daily Papers #1): Benchmark of 50 physics research tasks (41 open problems) with programmatic verifiers. Across 1,200 six-hour agent runs (20 model-harness configs), agents advanced beyond literature references on 30/41 open problems and produced 35 new verified scientific results (e.g., optimal distances for quantum error-correcting codes, proofs of periodic three-body orbits, charge configurations beating Maxwell conjecture). Stronger on proofs/certified computations than pure new constructions. Top models (GPT-6.x, Claude, Gemini) lead.
- **ArtRL (Meta Superintelligence Labs / UC Berkeley / Princeton)**: Coding-agent-in-the-loop RL that rewrites tasks (instruction, env, solution, verifier) when signal dies. Boosts Qwen3.5-9B from 22.2% to 40.2% on Terminal-Bench 2.1 (vs 31% fixed-task RL). Gains scale to larger models.
- **NexTron**: GPU-agnostic training engine for frontier models (Physion Labs). New paradigm claims.
- Other: Verified GPU kernels (KCert), continued agent/robotics/world-model activity. HF papers led by OpenPhysics-Bench.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 16 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (48/96GB slices). Free accounts ~5 minutes/day for Gradio Spaces demos; can host up to 2 ZeroGPU Spaces (account >30 days). PRO ~40 min. Excellent for short high-VRAM demos.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier (fast LPU), Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Paperspace limited, SageMaker Studio Lab limited.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Strong support for DeepSeek V4.1 Flash (GGUF/EXL3), Qwen4 variants, new reward/edge models.
- New tools: Diffusers.js (browser WebGPU diffusion); Copilot cloud sessions with computer use (desktop apps + browser).

**Hosting & tools:**
- Open weights: DeepSeek V4.1 Flash + quants, Nemotron Decision, Qwen4 family, Phonon TTS, Kreflux Reward, SLM4ALL, Crashstral, etc.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama / Unsloth support. HF Spaces / Gradio + ZeroGPU for free high-end demos. Browser-native via Diffusers.js.
- Coding/agent tools: GitHub Copilot computer use in cloud sessions; free Gemini Agent; OpenAI Skydive (Mac computer use); Claude Code / others.
- Decision models: Nemotron 3.5 Decision, Gemini Decision 2, Cloudflare Clef 2 — for structured agent routing.

## Trending Themes
- DeepSeek open MoE dominance: V4.1 Flash (MIT, long context, coding gains) + aggressive quantization/packaging for local dual-GPU runs.
- Decision models for agents: Probabilistic scoring (not generation) for fast/cheap routing, safety, and tool choice. NVIDIA, Google, Cloudflare active.
- Autonomous scientific research: OpenPhysics-Bench shows agents making verifiable advances on open physics problems (proofs, certified results).
- Efficient edge & browser AI: Tiny TTS, 135M SLMs, Diffusers.js WebGPU, ZeroGPU demos.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
