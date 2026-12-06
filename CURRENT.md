# Current AI Briefing

**Last updated:** 2026-12-06

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 4 - Dec 6)
- **Black Forest Labs FLUNG 8B (Dec 4-5)**: First language model from the FLUX team. Language flow model using variational flow matching (not next-token prediction). Trained from scratch on ~1T open-source tokens. 7.9B params (9.0B with embeddings). Drafts 128-token blocks as noise and refines in parallel; averages ~4.8 tokens/fwd (up to 6.5 with early stop). Competitive with open discrete diffusion baselines on math (GSM8K ~88, MATH ~50), code (HumanEval ~71), and IF. Distillable for up to 13x speedup. Weights on HF (black-forest-labs/flung-8b). CC BY-NC 4.0 (non-commercial research). Paper: "Towards Training Your Language Flow Model from Scratch".
- **Multiverse Computing Ash (Dec 4)**: Compact VLA models from Physical Intelligence’s π0.5 via CompactifAI. Ash-Droid (1.51B) and Ash-Libero (1.46B) ~60% smaller, run offline on 8GB Jetson Orin Nano Super (~4 decisions/sec, ~230ms). Reported higher scores than original on MolmoSpaces (+10 pts), RoboLab, LIBERO-PRO in simulation. Revenue-capped license (free below ~$20M ARR). Weights on HF (gated).
- **Qwen4-35B-A3B (Alibaba / Qwen, ongoing)**: Still #1 on HF trending. Multimodal MoE (35B total / ~3B active), 1M context, Apache 2.0. FP8 quantized weights released (compatible with Transformers, vLLM, SGLang, etc.). Strong GGUF activity. Day-0 local support excellent.
- **NASA BridgeRNA (early Dec, on HF)**: Open-source ~45.6M param foundation model for gene expression. Trained on NASA spaceflight + NIH/public data (human + mouse). Near-0.90 correlation with 70% data masked; useful for astronaut health, cancer survival/drug sensitivity. Weights + code + viz portal. Apache-related.
- **Amazon Ergo**: Continues high on HF trending (#2). Open-weights coding/agent MoE. Fast/cheap on Bedrock.
- **MiniMax M4**: Large multimodal MoE (2.74T total / 66B active, 1M context), optimized for non-Nvidia (Huawei Ascend etc.). Open weights forthcoming. Strong agentic claims.
- **Other**: OpenRouter stealth tinsel-alpha (free small model, 1M context for coding/tools). Cognition $3B raise at $78B valuation (Devin deployment). HF blog on retrieval experiments (ColdWeight), Qwen4 local constraints, Ash edge budget.

### Hugging Face trending (as of Dec 5-6, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1
2. Amazon-FMR/Ergo (text-generation)
3. baidu/Unlimited-SVG (image-text-to-text)
4. unsloth/Qwen4-35B-A3B-GGUF
5. thinkingmachines/Inkling-2-Mini
(Other notables: prism-ml/Ternary-Bonsai, black-forest-labs/flung-8b climbing, kandinskylab, etc.)

Chinese labs and efficient multimodal/quantized models continue to dominate trending. Day-0 inference support remains excellent.

## Hugging Face & Ecosystem Updates
- Strong activity around Qwen4 (FP8, GGUFs, local inference).
- FLUNG 8B and Ash adding novel architectures (flow matching for language, extreme compression for robotics).
- Transformers native support for recent models (Molmo 3, Qwen4).
- Open scientific models (BridgeRNA, MedGemma 2, CellGemma) expanding domain applications.

## Research (recent arXiv / HF Papers ~Dec 3-6 focus)
- FLUNG paper: Scalable recipe for language flow models from scratch; better parallel decoding quality than discrete diffusion at matched scale; distillation for speed.
- Ash / CompactifAI: First public application of tensor-network compression to VLA/robotics; edge fit + benchmark gains in sim.
- Ongoing: MiniMax M4 tech details (MSA2 attention, KV offload), Chronos-3 (NL-guided time series), Molmo 3 3D VLM, agent efficiency, reward hacking, medical multimodal.
- Broader: Non-autoregressive generation (flow/diffusion), extreme compression for edge/physical AI, open bio foundation models, long-context sparse multimodal MoEs.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 6 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (half ~48GB / full ~96GB). Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases quota.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI, Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM, ModelScope, Paperspace limited, SageMaker Studio Lab limited.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for Qwen4-35B-A3B, FLUNG research, Molmo 3, Ash (edge-focused), etc.

**Hosting & tools:**
- Open weights gaining: Qwen4 family, Ergo, FLUNG (research), Ash (gated), BridgeRNA, Molmo 3, MedGemma 2.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos (incl. FLUNG Space).
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Cline, OpenCode, Cognition Devin continue to advance. Multi-agent frameworks active.

## Trending Themes
- Novel generation paradigms: Language flow matching (FLUNG) as viable alternative to autoregressive and discrete diffusion, with strong parallel decoding.
- Extreme compression for edge physical AI / robotics (Ash on 8GB Jetson from π0.5).
- Efficient long-context multimodal MoEs (Qwen4-35B-A3B) dominating open uptake and local deployment.
- Open scientific/biological foundation models (BridgeRNA for gene expression/space/cancer).
- Continued open-weight momentum from Chinese labs and specialized Western research releases.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical.
- Always independently verify benchmarks, licenses (esp. NC for FLUNG, revenue-capped for Ash), VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
