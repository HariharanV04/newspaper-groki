# Current AI Briefing

**Last updated:** 2026-12-23

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 22 – Dec 23)
- **Moonshot AI Kimi K3.2 Flash** (Dec 22): First Flash-series model — faster, cheaper everyday workhorse with 1M-token context and native image + video input. Optimized for domestic Chinese chips (Huawei Ascend 950DT, Alibaba T-Head Zhenwu) with no quality loss. Rolling out across Kimi Work, Kimi Code, Kimi.com and mobile app; API access and open weights planned in coming weeks. Pricing: $0.30/M input, $1.20/M output (cache $0.006/M). Aimed at high-volume extraction, classification, real-time assistants and as efficient sub-agents under the stronger K3.1 Pro.
- **Mistral 5 Flash & Nano** (NemoChonk previews, continued strong): Open-weight multimodal MoEs developed with NVIDIA via the Nemotron Coalition. Flash (422B total / ~24B active) scored 40 on Artificial Analysis Intelligence Index (highest open-weight outside China) and leads preliminary Cyber Index among open models. Nano (95B / ~7B active) fits a single Hopper. Available on Hugging Face, Mistral API and OpenRouter under Mistral Ecosystem Open-Weight 5 license. Low pricing.
- **Ant Group / AQ-MedAI Ichnia-base**: 35B MoE (256 routed experts, 8 active → ~3B active parameters) trained for research-loop agents. Reported strong results on BrowseComp, BrowseComp-ZH, Humanity's Last Exam (tools) and DeepSearchQA. Weights on HF.
- **Apple FLiTo**: One-step image-to-3D generator gained official paper link + ICLR 2027 venue listing; still climbing HF trending on earlier checkpoints.
- **Google GNM v4**: Generative aNthropometric Model expanded from head-only to full body (identity, expression, pose, eyes, teeth, tongue). Apache license.
- **Liquid AI LFM3-1.7B DFlash2**: Speculative draft models delivering up to 4.5× faster on-device decoding for quantized edge models.
- **Continuing strong**: Meta Muse Glimmer 1.5 (30B dense Apache local agentic), DeepSeek V4.1 Flash 1214 (still high downloads + low-cost APIs), Qwen4-35B-A3B and its GGUF packs, NVIDIA Nemotron-Labs Cascade-3, OpenAI GPT-Ada (Voyager) and Anthropic Claude 5.6 series from prior days.

### Hugging Face trending (as of Dec 23, 2026)
1. **mistralai/NemoChonk-Nano-95B-A7B-Preview**
2. **meta-models/Muse-Glimmer-1.5-30B** (and related GGUF packs)
3. **deepseek-ai/DeepSeek-V4.1-Flash-1214**
4. **Qwen/Qwen4-35B-A3B**
5. **nvidia/Nemotron-Labs-Cascade-3-30B-A3B**
6. mistralai/NemoChonk-Flash-422B-A24B-Preview, apple/FLiTo, LoyalAI/loyal-6gb, unsloth GGUFs, etc.

## Hugging Face & Ecosystem Updates
- Daily Papers and Hub activity focused on Ichnia (research agents), FLiTo (image-to-3D), GNM body model, and continued packaging of Muse Glimmer / DeepSeek / Qwen4 / NemoChonk.
- Liquid AI DFlash2 and MS-SWIFT 5.0 modular training components noted in recent HF blog coverage.
- Community quant and local inference support remains very active for the top trending models.

## Research (recent arXiv / HF Papers ~Dec 22-23 focus)
- GPT-6.3-Astra agent autonomously wrote C++ placement and routing tools for RISC-V designs that beat both OpenROAD and a leading commercial flow on all five PPA metrics with zero DRC/DRV violations (and transferred to an unseen design).
- Datum-4B (open-weight, scripted-simulator fine-tune) matched PEAR-27B on LIBERO robotics benchmark at roughly 1/880 the estimated training compute; online RL further improved multi-stage tasks; zero-shot transfer to a real robot arm.
- Proposer-composer harness (PCH) lifted OLMo-2-32B from 4.5% to 61.7% on heavily constrained math (Omega); models re-apply banned methods under new names; auxiliary feedback is not free lunch in agentic algorithm discovery.
- Other recent work: post-training loops improve hybrid/looped transformers; recursive self-improvement and multi-agent scientific co-design papers; feedback costs in agentic discovery.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 23 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota.
- Google Colab free: T4 when available (up to ~12 h, not guaranteed).
- Hugging Face ZeroGPU: Short shared Blackwell slices (useful for Gradio demos).
- Modal: $30 free compute credits/month on Starter.
- NVIDIA NIM / Build: Free serverless inference endpoints for many models (including large ones such as Kimi K3.1 Pro) for development.
- Google AI Studio, Groq free tier, OpenRouter `:free` models, Cloudflare Workers AI — all still available.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama, muse-inference, etc. remain excellent for Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4, NemoChonk and similar models.

**Hosting & tools:**
- Priority open weights: Kimi K3.2 Flash (weights pending), Mistral NemoChonk Nano/Flash, Ichnia-base, Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4 variants.
- Agent tooling continues to emphasize reliable harnesses, verification, long-horizon and recursive systems.

## Trending Themes
- Efficient open MoEs (Mistral NemoChonk, DeepSeek Flash, Kimi Flash, Qwen4) dominating practical use and HF activity; Chinese labs optimizing for domestic silicon.
- Specialized frontier capabilities (chip design agents, robotics efficiency, research-loop models).
- Local / consumer-hardware agentic models (Muse Glimmer) and free inference endpoints staying highly relevant.
- Agent infrastructure and self-improvement research maturing quickly.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use. Security of agent skills and third-party tools requires diligence.*
