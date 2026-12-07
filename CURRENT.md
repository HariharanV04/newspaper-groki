# Current AI Briefing

**Last updated:** 2026-12-07

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 5 - Dec 7)
- **Black Forest Labs FLUNG 8B (Dec 4-6)**: First language model from the FLUX team. Language flow model using variational flow matching (not next-token prediction). Trained from scratch on ~1T open-source tokens. 7.9B params (9.0B with embeddings). Drafts 128-token blocks as noise and refines in parallel; averages ~4.8 tokens/fwd (up to 6.5 with early stop). Competitive with open discrete diffusion baselines on math (GSM8K ~88, MATH ~50), code (HumanEval ~71), and IF. Distillable for up to 13x speedup. Weights on HF (black-forest-labs/flung-8b). CC BY-NC 4.0 (non-commercial research). Paper: "Towards Training Your Language Flow Model from Scratch" (arXiv 2612.06003). Continues to gain attention as a novel non-AR paradigm.
- **Ai2 DR Tulu 2 (Dec 1, ongoing relevance)**: 4B-parameter open deep-research agent trained via RL on simulated search environments (DR-Anything framework). SOTA among open DR agents on 9/10 benchmarks; within 0.9 pts of much larger Qwen3.5-397B on average. Full weights, code, environments on HF/GitHub. Apache-friendly openness. Training costs dramatically lower (~$17 vs thousands on live APIs).
- **Qwen4-35B-A3B (Alibaba / Qwen, ongoing)**: Still #1 on HF trending as of Dec 7. Multimodal MoE (35B total / ~3B active), 1M context, Apache 2.0. FP8 quantized weights and strong GGUF activity. Day-0 local support excellent in Transformers, vLLM, llama.cpp, etc. API ~$0.06/$0.36 per M tokens.
- **Hugging Face Transformers v5.26.0 (Dec 4)**: Native support for Qwen4 / Qwen4 MoE, Ai2 Molmo 3 (4B/8B 3D-aware VLMs), WeatherNext 2, Liquid Codec. Breaking changes to RotaryEmbedding and Indexers; kernels updated to mamba-ssm v6 / flash-attn4 v2.
- **Amazon Ergo**: Continues high on HF trending (#2). Open-weights coding/agent MoE (1.1T/55B active, 1M context). Fast/cheap on Bedrock.
- **MiniMax M4**: Large multimodal MoE (2.74T total / 66B active, 1M context). API available; open weights forthcoming. Strong agentic claims; internal notes on RL compute scaling.
- **Other**: Molmo 3 native in Transformers with high LIBERO scores; MedGemma 2 and CellGemma for scientific/medical; Inkling-2-Mini still high; NASA BridgeRNA gene expression model.

### Hugging Face trending (as of Dec 7, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1 (~5-6K likes, high downloads)
2. Amazon-FMR/Ergo (text-generation)
3. unsloth/Qwen4-35B-A3B-GGUF
4. baidu/Unlimited-SVG (image-text-to-text)
5. thinkingmachines/Inkling-2-Mini
(Other notables: cellgemma-e4b rising, medgemma-2, FLUNG 8B climbing in attention, MiniCPM5, etc.)

Chinese labs and efficient multimodal/quantized models continue to dominate trending. Day-0 inference support remains excellent.

## Hugging Face & Ecosystem Updates
- Strong activity around Qwen4 (FP8, GGUFs, local inference, uncensored variants).
- FLUNG 8B adding novel flow-matching architecture for language; research Space demos.
- Transformers v5.26.0 native support for Qwen4, Molmo 3 (no trust_remote_code).
- Open scientific models (BridgeRNA, MedGemma 2, CellGemma, DR Tulu 2) expanding domain applications and agent training.
- HF Hub activity: agents/MCP tools rising in Spaces; coding agents creating significant repo volume.

## Research (recent arXiv / HF Papers ~Dec 5-7 focus)
- FLUNG paper: Scalable recipe for language flow models from scratch; better parallel decoding quality than discrete diffusion at matched scale; distillation for speed.
- DR Tulu 2 / DR-Anything: Simulated environments for cheap scalable deep-research agent RL; no sim-to-real gap observed; SOTA open results with 4B model.
- Freehand (Microsoft): Minimal agent harness (shell + memory + cost meter) outperforms first-party harnesses (Codex, Claude Code, Gemini CLI) by ~5 pts at 49% lower cost on frontier models.
- PocketRL: Open-source RLVR codebase enabling 7B training on single RTX 5090, 27B on 4 GPUs without CPU offload.
- Hybrid-Recast: Convert Qwen3-8B to GQA-Mamba2 hybrid with ~15B tokens, recovering ~97.5% GSM8K while cutting cache memory significantly.
- Other: Agent architecture studies (IBM NeurIPS: up to 12 pts swing from harness); Meta on stronger models beating complex program search at equal compute; Stanford Hazy on fact transfer via rotation+scale between models; ongoing math formalization claims (caution on verification).
- Broader: Non-autoregressive generation (flow/diffusion), extreme compression for edge/physical AI, open bio foundation models, long-context sparse multimodal MoEs, agent harness design.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 7 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (half ~48GB / full ~96GB). Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases quota. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI, Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM, ModelScope, Paperspace limited, SageMaker Studio Lab limited.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for Qwen4-35B-A3B, FLUNG research, Molmo 3, Ash (edge-focused), etc.

**Hosting & tools:**
- Open weights gaining: Qwen4 family, Ergo, FLUNG (research), Ash (gated), BridgeRNA, Molmo 3, MedGemma 2, DR Tulu 2.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos (incl. FLUNG Space).
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Cline, OpenCode, Cognition Devin continue to advance. Multi-agent frameworks active. Minimal harnesses like Freehand showing efficiency gains.

## Trending Themes
- Novel generation paradigms: Language flow matching (FLUNG) as viable alternative to autoregressive and discrete diffusion, with strong parallel decoding.
- Extreme compression for edge physical AI / robotics (Ash on 8GB Jetson from π0.5).
- Efficient long-context multimodal MoEs (Qwen4-35B-A3B) dominating open uptake and local deployment.
- Open scientific/biological foundation models and deep research agents (DR Tulu 2, BridgeRNA, MedGemma 2).
- Continued open-weight momentum from Chinese labs and specialized Western research releases.
- Agent harness design: minimal vs complex (Freehand results); efficiency of RL training in simulation.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical.
- Always independently verify benchmarks, licenses (esp. NC for FLUNG, revenue-capped for Ash), VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
