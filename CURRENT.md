# Current AI Briefing

**Last updated:** 2026-12-30

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 29 – Dec 30)
- **OpenBMB MiniCPM-o 5.5** (weights open Dec 29, Apache-2.0): 35B-A3B MoE full-duplex omni-modal agent. Continuously processes live video + audio while speaking, reasoning, and calling tools (handles mid-sentence barge-in). Ships BF16/GGUF/AWQ/GPTQ with day-0 vLLM / vLLM-Omni / SGLang-Omni / llama.cpp-omni support. Runs locally on M4 iPad (~7.58 GiB optimized). Reports 76.6 Omni-StreamingEval, 86.4 FDB v1.5. First fully open full-duplex omni agent.
- **inclusionAI / Ant Group LLaDA3.0-Live** (open ~Dec 28-29): Full-duplex speech-to-speech model (Chinese/English). 7.9B MoE Thinker (1.3B active) + streaming audio encoder + Talker. Listens while speaking, interrupts cleanly (~990 ms resume). Top HF Daily Papers. Claims strong conversational dynamics (94.3 AA) and synthesis quality surpassing GPT-Realtime-2 on some metrics. ~22 GB weights.
- **Sand.ai MAGI-2** (weights open Dec 28): 482B total / ~27B active MoE for joint video + synchronized audio generation in one pass (T2V/I2V/R2V). 540p/720p at 12.5/25 fps. Inference code + Docker. MAGI Model Community License (non-commercial free). Major open video+audio model. Higgsfield announced post-trained MAGI-2 Pro (weights coming soon).
- **vLLM Semantic Router mobius-1-flash** (Apache-2.0): Looped Transformer decision model (~9B). Processes text/images/video/PDFs for zero-shot classification, extraction, scoring with calibrated confidence. Fast, low-resource (INT4 ~6.4 GiB).
- **inclusionAI DT-OCR-1.0** (Apache-2.0, 0.8B): Document OCR fine-tuned from Qwen3.5. Reads text, tables (OTSL→HTML), formulas (LaTeX). Claims top page-parsing.
- **Simeron Marlin-4B / 9B** (Apache-2.0): Parameter-free recurrent KV memory bolted onto looped LMs (Qwen3.5 base). Marlin-4B ~2.6 GB Q4, 256K context, strong local tok/s (114.9 on M4 Max). Efficient long-context option.
- **Speridlabs Mundus Dev**: Open-weights 3D world model runnable on single 24 GB GPU. Text/photos/panorama/Blender → explorable scenes. Static, limited range, custom license.
- **HF Diffusers 0.44.0** (Dec 29): Ideogram 4.6 dev (T2I + reference editing), experimental `diffusers serve` CLI for HTTP endpoints, Comfy/EntroPack quantization, hybrid tensor+context parallelism, new attention backends.
- **TRL updates**: Memory reductions and correctness fixes for training agents.

### Hugging Face trending (as of Dec 30, 2026)
Top: TelegramMessenger/TinyASR (#1, multilingual on-device ASR, Apache-2.0), zai-org/GLM-5.4 (#2, Loop Transformer), FermionResearch/Neutrino-2, meta-models/Muse-Glimmer-1.5-30B, Qwen/Qwen4-35B-A3B, sand-ai/MAGI-2 rising, openbmb/MiniCPM-o-5_5 newly trending, inclusionAI/Ling-3.3-flash, tencent/Hy4.1-flash. Strong ASR, video, and Chinese open MoE activity.

## Hugging Face & Ecosystem Updates
- Wave of practical full-duplex / omni-modal agents (MiniCPM-o 5.5, LLaDA3.0-Live) under Apache-2.0.
- Video+audio generation opens with MAGI-2.
- Diffusers gains serving and quantization tools.
- Continued strong day-0 support (vLLM-Omni, SGLang-Omni, llama.cpp) for new multimodal models.

## Research (recent arXiv / HF Papers ~Dec 29-30 focus)
- Top HF Daily Papers: LLaDA3.0-Live (full-duplex speech-to-speech), GWM-Elysium-v1 (agent-driven real-time omni world models), multi-robot predictive brains, kernel migration benches.
- Robotics: Coding-WAM (coding agent builds MuJoCo twin from RGB-D, lifts WAM success 54.6%→61.6% on unseen tasks). DM1-Flash continuing strong.
- Themes: real-time full-duplex interaction, agent-driven world models, embodied coding agents, efficient local inference.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 30 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota.
- Google Colab free: T4 when available (up to ~12 h).
- Hugging Face ZeroGPU: ~5 min/day free on shared RTX PRO 6000 Blackwell for Gradio demos; limited free Spaces.
- Modal: $30 free compute credits/month on Starter (card required).
- Fireworks AI: Free training on Inkling 2 Small and GLM-5.3-Flash through Jan 7, 2027.
- NVIDIA NIM free endpoints, Google AI Studio, Groq free tier, OpenRouter free models, Cloudflare Workers AI (10k Neurons/day) — all stable.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama, MLX excellent. MiniCPM-o, Marlin, Neutrino-2 practical on consumer/edge hardware; large models (MAGI-2, Ling, GLM) need multi-GPU or API.

**Hosting & tools:**
- Priority opens: MiniCPM-o 5.5 (full-duplex omni agent), LLaDA3.0-Live (speech), MAGI-2 (video+audio), Marlin (efficient long-context), Ling-3.3-flash, Hy4.1-flash, GLM-5.4, Muse Glimmer, Qwen4.
- Diffusers serve enables quick HTTP pipelines. Bleed design tool with agent MCP integration.

## Trending Themes
- Full-duplex / omni-modal agents going open (MiniCPM-o 5.5, LLaDA).
- Open joint video+audio generation (MAGI-2).
- Efficient local models with recurrent/looped architectures (Marlin, Neutrino, GLM-5.4).
- Chinese open models dominating HF trending and downloads.
- Real-time interaction, world models, and embodied coding agents in research.
- Stable free compute + strong local stacks enabling rapid experimentation.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims. Community licenses may restrict use. Security of agent tools requires diligence.*
