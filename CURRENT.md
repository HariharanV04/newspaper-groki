# Current AI Briefing

**Last updated:** 2027-01-02

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Jan 1 – Jan 2)
- **Arcee AI Neo-Flash-Base & Neo-Lite-Base** (weights open Jan 1): Second-generation ultra-sparse looped MoE base checkpoints under OpenMDW 1.1. Neo-Flash-Base: 426B total, ~7.04B active per single pass (~13.19B counting loops), middle 24 of 48 layers looped 3× (effective depth ~96), trained ~19 days on 18T tokens (40% code focus, 2,016 GB300s). Neo-Lite-Base: 206B total / 4.07B active, trained on 65T tokens (largest publicly reported budget for an open-weight model). Both 512K context, raw bases (not chat-tuned; post-trained versions promised). Extreme sparsity (128–144×). Multi-GPU / server scale (~852 GB BF16 for Flash, ~413 GB for Lite).
- **River AI River-1-Base** (weights open Dec 31, still dominant): 2.66T-parameter MoE base with 52.8B active per token (50.4× sparsity) and native 1M-token context. Trained by a 4-person team in ~60 days on 2,304 NVIDIA GB300s (15.42T tokens, high MFU ~57%, ~$7.5M). River Open Model License (commercial + fine-tuning OK, name requirement on derivatives). Largest downloadable open model; raw base (~5.32 TB BF16). Claims strong held-out performance vs higher-compute open peers.
- **xAI / SpaceXSI Grok 5 beta** (announced Dec 31, ongoing): 1.8T-parameter looped transformer oriented at coding, engineering, and knowledge work. Trained on 100T tokens using 220,000 NVIDIA GPUs over 11 days. Strong reported gains on specialized technical/engineering benchmarks; beta access. Closed weights.
- **Agnes AI Agnes 3.1 Flash & Pro** (Dec 31): Multimodal MoEs (text/image/video, 1M ctx, tool calling, selectable thinking). Flash Apache-2.0 and more practical to run; Pro larger under custom license. Strong maker coding/office scores.
- **Other notables**: inclusionAI LLaDA3.0-Air-Preview (self-speculative VLM), Sand.ai MAGI-2 (open video), China Telecom Xing4.1-Flash (Apache coding MoE), OpenBMB MiniCPM-o 5.5 (full-duplex omni), various Qwen/Hy/Ling efficient MoEs.

### Hugging Face trending (early Jan 2027)
Heavy activity around large sparse/looped MoEs (River-1-Base, Neo series, Agnes), full-duplex/omni agents (MiniCPM-o), video generation (MAGI-2), and efficient local models (Neutrino-2, Qwen variants, Muse-Glimmer). Chinese open models and new Western open efforts continue to lead volume.

## Hugging Face & Ecosystem Updates
- Wave of extreme-sparsity and looped MoE bases (Arcee Neo, River-1) pushing open frontier efficiency.
- Strong day-0 / near-day-0 inference support via SGLang, vLLM, Transformers, and local engines.
- Base checkpoints dominating recent large releases — expect post-trained / instruct variants soon.
- Continued open-weight volume from Chinese labs + emerging Western open teams.

## Research (recent arXiv / HF Papers ~Dec 31 – Jan 2 focus)
- **ABForge** (arXiv 2612.49973): Post-training framework (SFT + GRPO on Qwen-3-8B) for paper-grounded ablation design. Tasks: identify what to ablate and synthesize controlled experiments. Audit-in-the-loop CoT synthesis. ABForge-8B improves substantially on Ablation-Eval (e.g. objective ID 45.8→59.2, synthesis 51.8→67.8) and beats larger prior open models. Models/data on HF.
- **DreamOne** (arXiv 2612.51192): Video-only test-time self-improvement for unified world-action models. Model dreams candidate future videos for unseen robot tasks, self-filters successful ones via video understanding, and fine-tunes on them (no new action labels or physical trials). Large gains on unseen tasks in sim (LIBERO) and real Franka (~+40% reported in some setups).
- Other notable: MatDuet (agentic material extraction from video), HiBlock (hierarchical block-size for diffusion LLMs), various agent evaluation, self-improvement, and efficiency papers.
- Themes: paper-grounded scientific reasoning / experiment design, video-only self-improvement for robotics/world models, looped and sparse efficiency, agentic systems.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Jan 2 2027):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota for training/experiments.
- Google Colab free: T4 when available (up to ~12 h sessions; quota dynamic).
- Hugging Face ZeroGPU: Short daily quota (~5 min free signed-in) on shared RTX PRO 6000 Blackwell for Gradio demos. Limited free hosting of ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Inference.net: Up to $10,000 free compute grants for open-source AI projects.
- Fireworks AI: Free training on select models (e.g. Inkling 2 Small, GLM-5.3-Flash) through Jan 7, 2027.
- NVIDIA NIM free endpoints, Google AI Studio, Groq free tier, OpenRouter free models, Cloudflare Workers AI (10k Neurons/day), Lightning AI, and others remain stable.
- Local stacks: llama.cpp (recent BF16 activation options), Unsloth GGUF, vLLM, SGLang, Ollama, MLX, custom engines excellent. Efficient models practical on consumer hardware; largest (River-1, Neo-Flash, Agnes Pro) need multi-GPU or API.

**Hosting & tools:**
- Priority opens for local/self-host: Agnes 3.1 Flash, MiniCPM-o 5.5, various Qwen/Hy efficient MoEs, MAGI-2 (video).
- Strong serving recipes for new MoEs via SGLang/vLLM. HF Spaces + ZeroGPU best free high-end demo path.
- Managed options: Baseten, Modal, Fireworks, HF Inference Endpoints, RunPod/Vast.ai spot, etc.

## Trending Themes
- Extreme-sparsity and looped MoEs enabling massive open models (River-1-Base 2.66T/52.8B, Arcee Neo-Flash 426B with looping, Agnes) under permissive or open licenses.
- Base checkpoints dominating large releases; post-training pipelines (and research into automated experiment design like ABForge) accelerating.
- Open full-duplex / omni-modal agents and self-speculative/looped decoding for speed and depth.
- Agentic coding, computer-use, robotics, and world-model self-improvement (DreamOne video dreaming, WoRV-0, etc.).
- Efficient local models + stable free compute (Kaggle, ZeroGPU, NIM, Modal, grants) enabling rapid experimentation; largest models still multi-GPU/API.
- Continued Chinese open volume + new Western open efforts (River AI, Arcee).

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims. Community licenses may restrict use. Security of agent tools requires diligence.*
