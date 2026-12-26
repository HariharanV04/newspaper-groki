# Current AI Briefing

**Last updated:** 2026-12-26

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 24 – Dec 26)
- **inclusionAI / Ant Group Ling-3.3-flash** (open weights ~Dec 24-25): Native multimodal MoE, 560B total / 25B active parameters (same scale as Ling-3.2-flash from Dec 7). MIT license. 1M-token context, text + image + video input. Claims significant jump on Artificial Analysis Intelligence Index (from ~30 to 41), second among large open models; improved science scores and lower hallucination rate (~34.7% → 20.8%). Day-one on HF; needs multi-GPU for self-hosting but available via DeepInfra etc. at low cost (~$0.30/M input). Strong Christmas open-weight drop.
- **Tencent Hy4.1-flash** (open weights ~Dec 23-24): 220B MoE (~12B active per token, including large Engram n-gram tables ~63.5B). Multimodal (text + vision), 1M context. Hybrid attention (IndexPool sparse + sliding windows). Strong reported OSWorld scores (~74.9% task success). BF16 + INT4 weights on HF/ModelScope/AtomGit under custom Tencent Hy license. Day-0 vLLM and SGLang support. Positioned for agentic/office/frontend tasks.
- **Fermion Research Neutrino-2** (Dec 23-25): Extreme compression of a 26.4B looped Inkling-2-Mini into ~4.80-4.84 GB (sub-2-bit). Runs on fanless 16GB M5 MacBook Air. Optional decoding component boosts throughput. Demonstrates practical local looped reasoning.
- **Z.ai / Zhipu GLM-5.4** continues strong: Open weights of first Loop Transformer flagship (~754B, 28-layer block looped twice for effective depth ~106 layer passes, 1M context, vision/video). Claims 2T–3T level. MXFP8 ~780GB default. Day-0 major inference engine support. License review needed for commercial use (revenue thresholds noted in some reports).
- **Other notes**: Japan NII llm-jp-4.2-8b-thinking (same base as prior 8B, better post-training/RL lifts scores past older 33B); Agent-Venus family (multimodal agent MoEs); LLaVA-OneVision-2.5 (codec-native streaming video); various uncensored/quantized variants of Muse Glimmer and Qwen4. Anthropic Claude Opus 5.6 / Sonnet 5.6 (Dec 21) still relevant: 1M context, same pricing, strong on intelligence/cost indices.

### Hugging Face trending (as of Dec 26, 2026)
Top: meta-models/Muse-Glimmer-1.5-30B (#1), mistralai/NemoChonk-Nano-95B-A7B-Preview, zai-org/GLM-5.4 (rising), nvidia/Nemotron-Labs-Cascade-3-30B-A3B, deepseek-ai/DeepSeek-V4.1-Flash-1214, Qwen/Qwen4-35B-A3B. Neutrino-2 and various GGUF/uncensored quantizations climbing. Ling-3.3-flash and Hy4.1-flash gaining attention post-release.

## Hugging Face & Ecosystem Updates
- Wave of high-quality open multimodal MoEs from Chinese labs (Ling-3.3-flash MIT, Hy4.1-flash, GLM-5.4 Loop). Strong day-0 inference support.
- Extreme compression examples (Neutrino-2 ~4.8GB for 26B looped model) show progress for consumer local inference.
- Continued strong local stacks for Muse Glimmer 1.5 (including 720K context demos on 24GB), DeepSeek V4.1 Flash, Qwen4, NemoChonk.
- HF blog notes on episode-aware streaming for robot datasets, draft trees for edge decoding, MS-SWIFT 5.0 training modularity, and CPU-first training challenges.

## Research (recent arXiv / HF Papers ~Dec 24-26 focus)
- Top HF Daily Papers: 3DGameAgentBench (evaluating coding agents under changing game requirements), RSIBench (can AI agents improve their own harnesses? — models rewrite prompts/tools/memory while weights frozen; average gains, Claude leading), Organizational AGI concepts, ReSink (recurrent state vs attention sinks in hybrid LLMs).
- MoRA-World: Hybrid neural simulator (frozen 33B MiniMax H3 video diffusion + 3D guidance) lifts real-robot success from 18% to 66% on tabletop/mobile tasks; high sim-to-real correlation.
- LLaVA-OneVision-2.5: Codec-native full-frame-rate streaming intelligence (bitstream-aware visual budget).
- Other: Looped weight-space programming (LLM-written transformers for long algorithmic reasoning), KV cache efficiency papers (e.g. 2KB token shared cross-layer), continuous diffusion LMs, robot agents (RUA-R1), memory writers, shelf-life of LLM findings.
- Themes: agent self-improvement of harnesses, sim-to-real robotics, long-context efficiency, streaming multimodal.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 26 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota for training/experiments.
- Google Colab free: T4 when available (up to ~12 h, not guaranteed).
- Hugging Face ZeroGPU: Short shared Blackwell slices (~5 min/day free for Gradio demos; free accounts host limited ZeroGPU Spaces).
- Modal: $30 free compute credits/month on Starter.
- NVIDIA NIM free endpoints, Google AI Studio, Groq free tier, OpenRouter free routes (including some large models), Cloudflare Workers AI (10k Neurons/day) — all still available and useful.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama, muse-inference, etc. remain excellent. New large opens (Ling-3.3, Hy4.1, GLM-5.4) need multi-GPU; smaller/compressed ones (Neutrino-2, Muse Glimmer quant) practical on consumer hardware.

**Hosting & tools:**
- Priority open weights: Ling-3.3-flash (MIT large MoE), Hy4.1-flash (agentic), GLM-5.4 (Loop), Neutrino-2 (tiny local), Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4, NemoChonk.
- Agent tooling: Continued focus on harness self-improvement (RSIBench), memory systems, computer-use agents (e.g. FlashCUA), robotics simulators.
- Free LLM APIs and coding agents: Multiple free routes on OpenRouter/OpenCode for models like DeepSeek V4.1 Flash, Nemotron variants, etc.

## Trending Themes
- Christmas open-weight flood from Chinese labs: high-quality multimodal MoEs under permissive licenses (Ling-3.3 MIT) alongside Loop architectures (GLM-5.4) and extreme compression (Neutrino-2).
- Loop / recurrent depth for reasoning without pure parameter scaling (flagship + small models).
- Agent self-improvement of their own scaffolds/harnesses (RSIBench results positive across models).
- Sim-to-real robotics gains via neural simulators (MoRA-World 18%→66%).
- Practical local inference: 30B-class and compressed models on consumer GPUs/Macs; large models for multi-GPU or API.
- Stable free compute options continue to support developer experimentation.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use. Security of agent skills and third-party tools requires diligence.*
