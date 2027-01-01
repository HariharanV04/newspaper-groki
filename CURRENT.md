# Current AI Briefing

**Last updated:** 2027-01-01

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 31 – Jan 1)
- **River AI River-1-Base** (weights open Dec 31): Massive 2.66T-parameter MoE base model with only 52.8B active per token and native 1M-token context. Trained by a 4-person team in ~60 days on 2,304 NVIDIA GB300s (15.42T tokens, ~$7.5M compute, high MFU). Available on Hugging Face under River Open Model License (commercial use and fine-tuning permitted). Claims to outperform open models trained with 2–10× more compute. Largest downloadable open model to date; raw base checkpoint (not chat-tuned). ~5.32 TB BF16 shards.
- **Agnes AI Agnes 3.1 Pro & Flash** (weights open Dec 31): Twin multimodal MoEs with 1M context, image+video input, selectable thinking effort, and native tool calling. Flash: Apache-2.0, ~42B language params (~4.4B active) + 20B n-gram table in host RAM (~84 GB GPU before KV). Pro: ~147B (~8.3B active) + 51B n-gram (~198B total, custom license, ~345 GB GPU). Both strong on coding/office per maker evals (Pro 79.6 DeepSWE, 94.42 GPQA-Diamond); Flash more practical to run. Singapore-based team.
- **xAI / SpaceXSI Grok 5 beta** (announced Dec 31): 1.8T-parameter looped transformer for coding, engineering, and knowledge work. Trained on 100T tokens using 220,000 NVIDIA GPUs over 11 days. Claims to outperform all public models on real-world SpaceX/Tesla engineering benchmarks. Beta release; positioning as frontier for specialized technical work.
- **inclusionAI LLaDA3.0-Air-Preview** (continued strong, refined): 124B-total / 5.5B-active MIT VLM with self-speculative decoding (block diffusion draft + single AR verify on same weights). Reported 3.27× end-to-end speedup on general tasks. High author scores (93.33 AIME 2026, 86.11 GPQA Diamond, 73.03 Terminal-Bench 2.1). Native 262k context (YaRN to ~1M). ~233 GiB BF16; SGLang serving. Strong open reasoning/coding/tool-use VLM.
- **Other notables**: Sand.ai MAGI-2 (482B video gen, open weights + inference code, ~27B active); China Telecom Xing4.1-Flash (285B/17B-active Apache-2.0 coding MoE, 1M ctx, Ascend-trained); Alibaba Qwen-Audio-4 (full-duplex live voice agents + multi-lang ASR/TTS); Moonshot Kimi K3.2 Flash (1M ctx, multimodal, on Fireworks); Accio-Lab SkyCUA-27B (computer-use agent, Apache-2.0 + dataset).

### Hugging Face trending (as of Jan 1, 2027 / late Dec 31)
Top models include FermionResearch/Neutrino-2, openbmb/MiniCPM-o-5_5 (strong omni agent), Qwen/Qwen4-35B-A3B, meta-models/Muse-Glimmer-1.5-30B, sand-ai/MAGI-2, inclusionAI/Ling-3.3-flash, and others. Heavy activity in efficient MoEs, full-duplex/omni, video generation, and Chinese open models. 748 new open models cataloged on Dec 31 alone.

## Hugging Face & Ecosystem Updates
- Wave of large sparse MoEs and efficient multimodal models (River-1-Base, Agnes 3.1, LLaDA3.0-Air, MAGI-2).
- Self-speculative and looped architectures gaining traction for speed/reasoning depth without full param activation.
- Strong day-0 inference support continuing (SGLang, vLLM, Transformers, local engines like Abyss for Agnes/Xing).
- Continued open-weight dominance from Chinese and new Western teams; Grok 5 beta as closed/frontier counterpart.

## Research (recent arXiv / HF Papers ~Dec 30-31 / Jan 1 focus)
- Top / highly upvoted HF Daily Papers: WoRV-0 (compact 9B VLM for robot control with memory/reasoning from sim demonstrations; high success on RoboMME); Omni Agents' Last Exam (professional multimodal agent tasks); Reelvolve (recursively self-evolving code-video agents); Dory2.0 4B (looped LM whose accuracy improves with loops); VisionCoder (reinforcing physical understanding via executable code reconstruction); SkyCUA (real-time computer-use agents).
- Themes: agent self-evolution and harness improvement, sim-to-real robotics with memory, looped/self-speculative efficiency, world models and physical understanding, cost-aware and verifiable agent systems.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Jan 1 2027):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2× T4 (sessions ≤12 h, phone verification). Most predictable free quota.
- Google Colab free: T4 when available (up to ~12 h sessions).
- Hugging Face ZeroGPU: Short daily quota (~5 min free) on shared RTX PRO 6000 Blackwell for Gradio demos.
- Modal: $30 free compute credits/month on Starter.
- Inference.net: Up to $10,000 free compute grants for open-source AI projects (added late Dec).
- Fireworks AI: Free training on select models through Jan 7, 2027.
- NVIDIA NIM free endpoints, Google AI Studio, Groq free tier, OpenRouter free models, Cloudflare Workers AI (10k Neurons/day), Baseten free tiers — all stable.
- Local stacks: llama.cpp, Unsloth GGUF, vLLM, SGLang, Ollama, MLX, custom engines (e.g. Abyss for high tok/s on Agnes/Xing) excellent. Efficient models (Agnes Flash, MiniCPM-o, Neutrino-2) practical on consumer hardware; large ones (River-1, Agnes Pro, LLaDA Air, MAGI-2) need multi-GPU or API.

**Hosting & tools:**
- Priority opens for local/self-host: Agnes 3.1 Flash, LLaDA3.0-Air-Preview, MiniCPM-o 5.5, MAGI-2 (for video), Xing4.1-Flash, Qwen4 variants.
- Strong serving recipes available for new MoEs via SGLang/vLLM. HF speech-to-speech for local voice agents.
- Baseten, Modal, Fireworks, HF Inference Endpoints among top managed hosting options.

## Trending Themes
- Massive sparse MoEs and efficient activation (River-1-Base 2.66T/52.8B active, Agnes, LLaDA) enabling frontier-scale open models.
- Open full-duplex / omni-modal agents and self-speculative/looped decoding for speed and depth.
- Agentic coding, computer-use, and robotics advances (SkyCUA, WoRV-0, Xing) alongside Chinese open dominance and new Western open efforts (River AI).
- Interactive world models, agent self-evolution, and physical understanding in research.
- Efficient local models + stable free compute enabling rapid experimentation; largest models still multi-GPU/API.
- Real-time voice/audio and video generation advances.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims. Community licenses may restrict use. Security of agent tools requires diligence.*
