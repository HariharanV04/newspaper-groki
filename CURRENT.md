# Current AI Briefing

**Last updated:** 2026-12-22

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 21 - Dec 22)
- **OpenAI GPT-Ada** (Dec 21): Frontier model introduced via new Voyager program for complex tasks. Chip design: generated RISC-V CPU cores with simulations showing ~5x faster average performance than reference (more than double the uplift from prior GPT-6.3 Astra). Coding: produced a 375,000-line JavaScript engine from a single prompt. Physics: assisted with simpler accelerating-universe models in M-theory and methods to simulate the full Standard Model over time. Positions as advancing specialized scientific and engineering frontiers.
- **Anthropic Claude Opus 5.6 and Sonnet 5.6** (Dec 21-22): Released with large gains in coding, visual/spatial reasoning, and computer use at unchanged prices. New safeguards route some high-risk requests (including certain capabilities-research work) to older models; Anthropic tested a first 14-day "speed limit" pause. Backlash and discussion around the safeguards limiting some advanced uses. Strong reported performance in agentic and 3D/spatial tasks.
- **DeepSeek V4.1 Flash 1214** (Dec 21 updates): Available on Together AI at $0.24 input / $0.96 output per 1M tokens (undercuts many frontier models by 70%+ on coding agent tasks). 552B total / ~16B active MoE, 1M context, parallel tool calls, image input, MIT license. Coding Agent Index ~49 (tying larger models), Terminal-Bench gains, OSWorld strong. Jointly trained on Huawei Ascend 950DT + Nvidia GPUs. Still #1 on HF trending with heavy GGUF/quant packaging.
- **TaichuAI ZDTaichu5.1-4B** (Dec 21): Fully open-sourced 4B multimodal embodied foundation model for robotics. Accepts text, images, multi-view, video; outputs natural language reasoning, structured plans, and executable Python code for robot control. Based on Qwen3.5-4B + C-RADIOv4-H vision encoder. Strong gains on spatial perception, reasoning, and embodied benchmarks vs prior larger model and base. Weights on Hugging Face and ModelScope.
- **Kimi K3.2 Flash** (Dec 22): Moonshot/Kimi's new small, low-cost model priced at $0.30 per million input tokens, 1M-token context. Scores 43 on Artificial Analysis Intelligence Index (above median). Open weights expected soon.
- **Continuing strong from prior days**: Meta Muse Glimmer 1.5 (30B dense Apache 2.0 local agentic/coding, 1M context, single consumer GPU/Mac, high AA for size, muse-inference); Mistral 5 Nano/Flash (NemoChonk efficient MoE); NVIDIA Nemotron-Labs Cascade-3 (3B-active coding specialist); Prime Intellect INTELLECT-4 (recursive agents); HF SmolSwarm-9B.

### Hugging Face trending (as of Dec 22, 2026)
1. **deepseek-ai/DeepSeek-V4.1-Flash-1214** — still #1 (high likes/downloads, strong GGUF packaging wave)
2. **mistralai/NemoChonk-Nano-95B-A7B-Preview** — strong
3. **meta-models/Muse-Glimmer-1.5-30B** and related GGUF packs (high local interest)
4. **Qwen/Qwen4-35B-A3B** + uncensored/GGUF/quant variants (unsloth, AtomicChat, etc.)
5. **nvidia/Nemotron-Labs-Cascade-3-30B-A3B**
6. apple/FLiTo, LoyalAI/loyal-6gb, community packs, and others.

## Hugging Face & Ecosystem Updates
- HF Blog highlights: Microduck’s agent stack closer to real-robot test (hardware-in-the-loop with Jetson + Isaac Sim); MS-SWIFT 5.0 modular training components; Qwen4 multi-effort coding adapter (low/high/xhigh with one LoRA); Granite Switch 4.1.2 for smaller specialized routing layers; up to 4.5x faster LFM3 on laptops/phones with DFlash2 drafters; prompt engineering insights for Nemotron Arabic ASR.
- DeepSeek V4.1 Flash packaging and local support continue dominating downloads. Muse Glimmer 1.5 gaining traction for consumer-hardware agents (eomoe and other local engines improving speeds).
- Community: Uncensored/GGUF packs for Qwen4 and others circulating; eomoe v0.9.3 improving large-model performance on 8GB GPUs.

## Research (recent arXiv / HF Papers ~Dec 21-22 focus)
- Agent systems and verification: TwinEnv-Bench (counterfactual evaluation of reactive/proactive environment adaptation in software agents beyond simple sandboxes); Recursive Task Evolution (learner-guided task construction for terminal agents); vHarness (formal verification of AI agent harnesses via microkernel architecture, e.g. DeepSeek-style); FEAL (First Exam for Agentic Laboratories — agents on scientific lab tasks with high failure rates on evidence interpretation); Cirrus-Search (self-improving search agents via policy-guided task synthesis, 85.6% on BrowseComp); Web2LongTraj (scaling long-horizon agent trajectories from natural web corpora for mid-training).
- Other high-upvote: AASIST4 (large-scale speech deepfake detection across foundation models, data, and benchmarks); ARC-AGI-3D (physics-based abstract goal task execution in 3D environments); Recurva (infrastructure for recursive self-improvement algorithms).
- Ongoing themes: agent reliability, harness verification, self-improving systems, long-horizon/embodied agents, efficient local inference, verification of AI science.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 22 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (48/96GB slices). Free accounts ~5 minutes/day for Gradio Spaces; limited hosting of ZeroGPU Spaces. Ideal for short high-VRAM demos.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (T4/L4 options).
- Others: Cloudflare Workers AI, Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Daytona/E2B sandbox credits.
- Cheap paid: H200 rental ~$4.41/hr (Vast.ai, slightly down). Hostinger hourly single Nvidia GPUs from low rates.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs, muse-inference, eomoe. Strong/expected support for Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4, Mistral NemoChonk, Nemotron Cascade, etc. 30B-class models increasingly practical on consumer hardware.

**Hosting & tools:**
- Open weights priority: DeepSeek V4.1 Flash (cheap efficient), Muse Glimmer 1.5 (local agents), ZDTaichu 4B (robotics), Mistral NemoChonk, NVIDIA Cascade-3.
- Inference: Transformers / vLLM / llama.cpp / Ollama / Unsloth / muse-inference. HF Spaces + ZeroGPU for free high-end demos.
- Agent tooling: Continued focus on reliable harnesses, evaluation, verification (vHarness), multi-agent, recursive/long-horizon.
- **Security note**: Ongoing campaign flooding skills.sh with malicious agent skills that drop Windows infostealers (fake install counts, targeted crypto/passwords). Always cross-check skills before adding to agents.

## Trending Themes
- Specialized frontier capabilities: GPT-Ada advancing chip design, large-scale coding, and physics simulation; Claude 5.6 improving computer use and spatial reasoning (with tighter safeguards).
- Efficient open models as the practical default: DeepSeek V4.1 Flash still dominates HF downloads with low cost and strong agent packaging; smaller active-parameter MoEs and dense local models (Muse Glimmer) closing gaps.
- Embodied and robotics AI accelerating: Compact multimodal models like ZDTaichu5.1-4B generating executable robot control code.
- Agent infrastructure maturing: Verification of harnesses, self-improving task generation, long-horizon trajectory scaling, and reliability research.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical for privacy and consumer-hardware deployment of capable models. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use. Security of agent skills and third-party tools requires diligence.*
