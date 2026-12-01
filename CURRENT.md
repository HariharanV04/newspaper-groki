# Current AI Briefing

**Last updated:** 2026-12-01

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Nov 30 - Dec 1)
- **Ai2 Olmicro release (Nov 30)**: Fully open suite of five hybrid base language models (275M, 450M, 810M, 1.4B, 2.7B parameters). Architecture: 80% recurrent Gated DeltaNet layers + 20% full attention, no positional encodings, 64K context. Released with training data, code, evaluation results, and 1,707 intermediate checkpoints (every 1,000 steps, with optimizer state). Olmicro 2.7B averages 56.5 on OlmoBaseEval, matching SmolLM3 3B (56.7) while using less than half the tokens (5.27T vs 11.2T). Smallest models show strong post-training gains (e.g., RL doubles MATH-500). First of Ai2's "Beyond the Model" series. Apache 2.0. Weights on HF (allenai/olmicro-*), code on GitHub. Designed for accessible research on modern LMs at modest compute.
- **Hugging Face Fall 2026 State of Open Source report (Nov 30)**: Open models now trail proprietary frontier by only a few months at roughly one-tenth the cost. Qwen3.8-27B: fastest likes ever (13k+ in first month, 18k+ in three). Majority of most-liked open models from Chinese labs (Qwen, Kimi, DeepSeek). Coding/agents close to proprietary (e.g., GLM-5.3/Kimi K3 ~69% DeepSWE vs Fable 5 70%, at ~70% lower cost). Science still lags (Intelligence Index ~32 vs Claude Opus 5.5 58). Hub >3M models; agent-tagged repos ~1/7 new in Sept. Western open (Inkling-2-Mini fastest Western debut) also strong. Nemotron 3.5 Lightning leads all-time downloads.
- **HF Official Benchmarks Daily (2026-11-30)**: 65 official benchmarks, 1,589 leaderboard entries. New #1 on finance_agent: deepseek-ai/DeepSeek-V4.1-Flash (65.428). Leading orgs by #1 spots: FINAL-Bench (11), moonshotai (6), zai-org (6), Qwen (3), deepseek-ai (3). Notable #1s: Intern-S2-Preview-397B (MMLU-Pro 89.75), Darwin-180B-RSI (GPQA 94.44), Kimi-K3.1-Pro (HLE 70), Ornith-1.5-397B (SWE-bench_Verified 86), Inkling-2-Small (SWE-bench_Pro 97.7), etc. Self-reported; settings vary.
- **Inkling-2-Mini still #1 trending on HF** (Thinking Machines Apache looped MoE multimodal). Ternary-Bonsai-2.5-27B-GGUF high (ternary ~6GB local agent). Other strong: Sulphur-3, LTX-2.5, Kandinsky-ImageSR-2.0, Nemotron Image, OCRia-nano-1, various Inkling GGUFs/quant/abliterated.
- Other recent: Mistral Multimodal Embed (Nov 30, open weights), NVIDIA Nemotron Parse 3.5 (document extraction pipeline), ongoing ERNIE-5.5-Flash-Preview, Ling-3.2-air, etc.
- HF Blog: AutoFA (NVIDIA failure-to-testable-targets toolkit), on-device translation as systems problem (Arm), KVAE-3.0 latent design for multimodal (Kandinsky).

### Hugging Face trending (as of Dec 1 ~04:45 UTC)
1. thinkingmachines/Inkling-2-Mini (image-text-to-text, ~7K likes)
2. prism-ml/Ternary-Bonsai-2.5-27B-GGUF (text-generation, rising)
3. SulphurAI/Sulphur-3
4. unsloth/Inkling-2-Mini-GGUF (millions of downloads)
5. kandinskylab/Kandinsky-ImageSR-2.0
6. Lightricks/LTX-2.5 (image-to-video)
7. ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF
8. nvidia/Nemotron-Labs-Image-30B-A3B
9. AtomicChat/Inkling-2-Mini-Uncensored-GGUF
10. llamaindex/OCRia-nano-1
(Plus Ling-3.2-air, ERNIE-5.5-Flash-Preview, Qwen3.8-27B, etc.)

Strong continued activity on efficient local/quantized models (Inkling variants + ternary Bonsai), image/video generation, and specialized open models. Olmicro adds fully open small hybrid research models.

## Hugging Face & Ecosystem Updates
- Fall 2026 State of Open Source report: open models near frontier at low cost; Chinese labs dominant in likes; agent/coding strong, science lagging; Hub growth and open data/checkpoints emphasis.
- Daily official benchmarks update (QuantID) highlights shifts (DeepSeek on finance_agent) and leadership by FINAL-Bench, Moonshot, Z.ai/Qwen orgs.
- Day-0/strong support continues for new open models across Transformers, vLLM, SGLang, Unsloth, llama.cpp, MLX.
- Local/edge accessibility accelerating with ternary/quantized efficient models and GGUF dominance. Inkling Mini and Ternary Bonsai practical on consumer hardware. Olmicro enables research at modest compute with full transparency.
- HF Blog recent themes: failure analysis (AutoFA), edge AI systems, multimodal latents, document pipelines.

## Research (recent arXiv / HF Papers ~Nov 30 - Dec 1 focus)
- **Olmicro (Ai2)**: Scaling down hybrid models (Gated DeltaNet + attention) with full openness (data, code, 1707 checkpoints). Competitive base performance with fewer tokens; strong post-training potential. Tech report and models released Nov 30.
- Ongoing themes: agent context management (NVIDIA model-driven API gains), co-evolution limits (CoEvoBench), autoresearch harness design (context folding + skill deletion in MLEvolver), agent benchmarks (AppSci-Bench, etc.), efficiency (ternary/looped/recurrent).
- Recent arXiv highlights (around Dec 1): papers on AI search visibility/metrics, building agents (AppSci-Bench), high-quality math pretraining data (Nemotron-CC-Math), multimodal hallucination reduction, physics olympiad solving (PhysElite), etc.
- Broader: Agent benchmarks, memory/context management, open small-scale research models, efficiency architectures.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 1 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments/fine-tuning. Phone verification. No card.
- Google Colab free: T4 when available, session/quota limits (not guaranteed).
- Hugging Face ZeroGPU: Short daily shared high-end GPU minutes (5 min free) for Gradio Spaces (PRO much more). Demo-oriented. RTX Pro 6000 Blackwell.
- Modal: $30 free credits/month on Starter.
- Lightning AI: Free credits / studios (up to ~50 GPU hours).
- E2B sandboxes: One-time $100 usage credits on Hobby (no card).
- Cloudflare Workers AI, Groq free tier, Google AI Studio (Gemini free tier), OpenRouter free models, NVIDIA NIM free endpoints, ModelScope, Paperspace Gradient.
- Startup/student programs: GMI Cloud SCALE (up to $40k+), Runpod, Modal for Startups, NVIDIA Inception, Denvr AI, InovIA Portugal supercomputing vouchers, etc. Anyscale $100 signup, etc.
- Local: llama.cpp, Unsloth GGUFs (Inkling, Bonsai ternary, Qwen), MLX. Strong options for consumer hardware. Olmicro models suitable for research on modest GPUs.

**Hosting & tools:**
- Open weights gaining: Olmicro (full transparency), Inkling Mini, Ternary Bonsai, Ling family, ERNIE, Nemotron, etc.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Devin, Google Antigravity, Cline, OpenCode/Qoder. Multi-agent frameworks advancing.
- Inference: Strong support for new open models. Unsloth for local fine-tuning. TRL for distillation/SFT.

## Trending Themes
- Efficient open local models: Ternary quantization (Bonsai ~6GB), looped MoEs (Inkling Mini still dominant on HF), GGUF dominance for consumer hardware. Fully open small hybrids (Olmicro) for research.
- Open models closing gap to proprietary at 1/10 cost (HF Fall 2026 report); Chinese labs leading likes; coding/agents strong, science lagging.
- Full openness in research models: data, code, intermediate checkpoints (Olmicro, Apertus, etc.).
- Agent benchmarks, context management, and co-evolution limits.
- Autoregressive / agentic image and video generation (Nemotron, LTX-2.5, Kandinsky).
- Free/low-cost compute stable (Kaggle primary); local stacks remain key for privacy and cost. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
