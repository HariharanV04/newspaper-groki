# Current AI Briefing

**Last updated:** 2026-12-13

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 12 - Dec 13)
- **OpenAI GPT-6.3 Astra** (Dec 11-12): New flagship. Native audio and video processing (as tokens, no transcripts/frames first). Persistent mode in Codex/Responses API works autonomously for hours to over 24 hours on one task, improving math research problems from 67.3% to 78.5% with time. Strong on Terminal-Bench 4.1 (67.3% at ~$4.40/task vs Claude Fable 5.2 65.8% at ~$50). Artificial Analysis Intelligence Index 64 (#2 behind Fable 5.2 at 65). Pricing unchanged ($8/$0.40/$40 per M tokens). 3x usage limits for ChatGPT Plus/Pro/Business. 25% faster API. Available in ChatGPT, Codex, API (`gpt-6.3-astra`), and GitHub Copilot. System card notes Critical cyber, High bio/chem and self-improvement.
- **ACE-Music/ACE-Music-V1-Flash**: Local song generator on 8GB laptop GPU. Based on Qwen3.5-2B-Base as looped transformer. Claims #1 on Artificial Analysis vocals leaderboard. On HF, rising in trending.
- **thinkingmachines/Inkling-2-Mini-Base**: Pretrained base checkpoint for Inkling 2 Mini (26.4B MoE). Apache-2.0, intentionally unaligned. Text+image in, text out. On HF.
- **SteelmanLabs/Dexter-1-0.8B**: Vision-language-action model for computer use. Watches screen as video, moves cursor (click, drag, scroll) from one instruction. Ships with MCP server. 0.8B.
- **Kakao Kanana-2-o-1.3b**: On-device omnimodal (text/image/audio). Already noted; quantized variants for edge.
- **Cloudflare Clef 2**: Decision model (MoE Qwen4 backbone, 65k context, up to 32 images). Apache 2.0 on Workers AI. Faster, cheaper.
- **Aleph Alpha Bienenelfe-Mini**: Small English-German MoE (~11.9B / 0.65B active). All training stages open (base, SFT, RL, distillation) under Apache 2.0. Research, not for production.
- **InclusionAI Ling-3.2-flash**: 560B MoE (25B active), 1M context, multimodal (text/image/video). Strong on coding/agent benchmarks (e.g. DeepSWE 72.1%).
- **Ai2 Molmo 3**: Open 4B/8B vision models with 3D spatial understanding (depth, normals). Beats larger APIs on internal depth/normal evals. Full open (data, code, datasets).
- Ongoing: Qwen4-35B-A3B remains clear #1 on HF trending with massive GGUF activity. Midjourney V9 released (live previews, 4K upscaler, thinking mode).

### Hugging Face trending (as of Dec 13, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1
2. Quantized variants (ISTA-DASLab GSQ-RCO-GGUF, unsloth GGUF, AtomicChat uncensored)
3. ideogram-ai/Ideogram-4.6-dev
4. CohereLabs/cohere-transcribe-2.0
5. Nanbeige/Nanbeige4.3-3B
6. baidu/Unlimited-SVG
7. ACE-Music/ACE-Music-V1-Flash (newly rising into top 10)
(Strong Qwen4 dominance continues; new audio/music and computer-use models appearing.)

## Hugging Face & Ecosystem Updates
- New open releases: ACE-Music song gen, Inkling base, Dexter computer-use VLA, Clef 2, Bienenelfe-Mini stages, Ling-3.2-flash, Molmo 3 details.
- Qwen4-35B-A3B and variants continue to dominate trending and downloads.
- Strong day-0 support in vLLM, SGLang, Transformers, llama.cpp, Ollama for recent opens.
- Continued activity around multimodal, agents, ASR, and robotics/world-action models.

## Research (recent arXiv / HF Papers ~Dec 12 focus)
- FM-Pochi-32B: Fully open 32B (weights, data, code, checkpoints) reaches IMO medal level (bronze 2026, silver-eq 2025).
- Mini-Frontier-Lab: Agents automating AI research / training LLMs from scratch — expert thresholds on only ~3.4% of tasks.
- Diffusion LLMs: ZAYA1.5 and related (SC-dLLM) for faster decoding without separate draft models.
- Ongoing: agentic systems, physical video generation (SoPhy), 3D coding survey (top HF Daily Papers), belief-grounded agents (B-MEM), video arrow-of-time issues.
- HF Daily Papers: 3D Coding foundations leading upvotes; generative video rendering high.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 13 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell. Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM free endpoints, Paperspace limited, SageMaker Studio Lab limited.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for new open models including Qwen4-35B-A3B, ZAYA, Nanbeige, LFM3, Kanana, ACE-Music, etc.

**Hosting & tools:**
- Open weights: Qwen4 family, Nanbeige4.3, LFM3, ZAYA, Kanana, ACE-Music, Dexter, Inkling, Clef 2, etc.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos.
- Coding/agent tools: GitHub Copilot (GPT-6.3 Astra GA), Claude Code, OpenAI Codex, Cursor, Cline. Claude Duet (proactive agent with own cloud computer) out of research preview. Charmbracelet Crush v1.0 terminal agent.

## Trending Themes
- Frontier persistent agents: GPT-6.3 Astra's >24h autonomous mode and native multimodal perception advance long-horizon work at competitive cost.
- Efficient open small/medium models and specialized VLAs: Dexter computer-use, ACE-Music local song gen, on-device omni (Kanana), diffusion decoding.
- Continued Qwen4-35B-A3B dominance on HF trending and local deployment.
- Fully open IMO-level math models (FM-Pochi-32B) and limits of agentic research automation (Mini-Frontier-Lab).
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical.
- Always independently verify benchmarks, licenses (esp. NC for some research models), VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
