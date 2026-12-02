# Current AI Briefing

**Last updated:** 2026-12-02

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 1 - Dec 2)
- **Ai2 DR Tulu 2 (Dec 1)**: Fully open deep research agent. DR-Tulu2-4B (4B params, no distillation, trained from Qwen3.5-4B via RL). Sets new SOTA among open DR agents on 9 of 10 benchmarks. Outperforms strongest open baseline (Tongyi DeepResearch + page summarizer) by 9.7 points average across general web, financial, and scientific research; beats agent on much larger Nemotron 3 Super 120B-A12B by >8 points. Trained in simulated environments via DR-Anything framework (local document collections + BM25, costs ~$17.52 vs $4,548 live web). 128k context, up to 150 tool calls. No observed sim-to-real gap. Second of Ai2's Beyond the Model series. Full weights, code, environments, tech report released on HF/GitHub.
- **Ai2 Olmicro (Nov 30 / ongoing)**: Five fully open hybrid base models (275M–2.7B). 80% Gated DeltaNet + 20% attention, 64K context. 2.7B competitive with SmolLM3 3B at half tokens. Full data, code, 1,707 checkpoints. Apache 2.0.
- **Amazon Ergo (Dec 1)**: Amazon's first open-weight model. 1.1T total / 55B active MoE, 1M context window. Built for software engineering and long-running agent work. Weights on HF (MXFP4, MXFP8, BF16) under Amazon Ergo open-weight license (not standard OSS; $20M reseller restriction noted). Pricing ~$1 per million input tokens on Bedrock. Positioned as best US open model at coding.
- **Google DeepMind CellGemma (Dec 1)**: Open foundation model predicting how human cells respond to drugs, immune signals, and genetic changes. Enables in-silico screening; helped identify ways to make resistant tumors respond to CAR-T. Open weights.
- **NVIDIA Nemotron 4 family (Dec 1)**: Announced Nemotron 4 Super (highest efficiency in class, 5x faster token gen with frontier accuracy for agentic tasks including coding/enterprise; early 2027). Open models for financial services, self-driving, healthcare. GR00T 2 (open frontier world action model on Cosmos for robotics). Alpamayo 2 Edge for physical AI/autonomy. CodonFM 5B available now. Nemotron 3.5 Decision mid-December. Available on HF, OpenRouter, etc.
- **Mistral Clipstral (Dec 1)**: Open-weights multimodal embedding model.
- **Other**: GLM-5.4 API available (Z.ai, Loop Transformer ~750B scale, 1M context, multimodal). Hugging Face patched Jinja2Shell (Transformers 5.22.2) supply-chain vulnerability.

### Hugging Face trending (as of Dec 1-2)
1. thinkingmachines/Inkling-2-Mini (image-text-to-text, high likes/downloads)
2. prism-ml/Ternary-Bonsai-2.5-27B-GGUF
3. SulphurAI/Sulphur-3
4. unsloth/Inkling-2-Mini-GGUF (millions of downloads)
5. kandinskylab/Kandinsky-ImageSR-2.0
(Plus Nemotron Image, LTX-2.5, various GGUFs.)

HF Fall 2026 State of Open Source: Open models trail proprietary by 2-5 months at ~1/10 cost. Strong on coding/agents (Kimi K3 near GPT-5.5/Sol). Science lags. Chinese labs dominate most-liked models. Hub >3M models.

## Hugging Face & Ecosystem Updates
- Ai2 Beyond the Model week: Olmicro + DR Tulu 2 fully open releases emphasizing transparency (data, code, environments, checkpoints).
- HF security: Jinja2Shell patch in Transformers for template-based RCE risk.
- Day-0 support strong for new open models (Unsloth, vLLM, llama.cpp, etc.).
- Trending emphasizes efficient local/quantized (Inkling, Ternary Bonsai) and specialized open research models.

## Research (recent arXiv / HF Papers ~Dec 1-2 focus)
- **DR Tulu 2 / DR-Anything**: Simulated environments for deep research agent RL; no sim-to-real gap; small models outperform larger open baselines via better training design. Tech report released.
- **Olmicro**: Hybrid recurrent+attention scaling with full openness; competitive at reduced compute.
- **CellGemma**: Foundation model for cellular response prediction in biomedicine.
- Ongoing: Agent harnesses (IBM CUGA: multihop success 19% → 52.8% via harness not model), efficiency (PocketRL cheap RL on single GPU), speculative decoding (DMTP), agent reliability, multimodal, scientific agents.
- Broader themes: Simulated training environments, full transparency in open research models, agent post-training, bio/scientific foundation models.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 2 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments/fine-tuning. Phone verification. No card.
- Google Colab free: T4 when available, session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared RTX PRO 6000 Blackwell (up to 48GB slice), few minutes/day (5 min free) for Gradio Spaces demos. PRO increases quota.
- Modal: $30 free credits/month on Starter (serverless GPU).
- Lightning AI: Free studios/credits (restarts every few hours).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio (Gemini free), OpenRouter free models, NVIDIA NIM free endpoints, Paperspace Gradient limited free.
- Startup/student programs: GMI Cloud SCALE (up to $40k+), Runpod, Modal for Startups, NVIDIA Inception, Denvr AI, InovIA Portugal supercomputing, etc.
- Local: llama.cpp, Unsloth GGUFs (Inkling, Bonsai ternary), MLX. Strong for consumer hardware. Small models like Olmicro and DR Tulu 2 suitable for research on modest GPUs.

**Hosting & tools:**
- Open weights gaining rapidly: DR Tulu 2, Olmicro, Ergo, CellGemma, Clipstral, Nemotron family.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Devin, Google Antigravity, Cline, OpenCode. Multi-agent frameworks and harnesses advancing (CUGA lessons).
- Inference: Strong support for new open models. Unsloth for local fine-tuning. TRL for post-training.
- HF Spaces / Gradio for demos; ZeroGPU for free high-end inference demos.

## Trending Themes
- Fully open deep research agents trained in simulation (DR Tulu 2 / DR-Anything): small models, low cost, transferable skills, full reproducibility.
- Open models closing gap to proprietary at 1/10 cost (HF Fall 2026); Chinese labs leading likes; coding/agents strong, science lagging.
- Full openness in research models: data, code, intermediate checkpoints, environments (Olmicro, DR Tulu 2).
- Bio/scientific foundation models (CellGemma).
- Efficient local models: Ternary (Bonsai), looped MoEs (Inkling), hybrid architectures (Olmicro).
- NVIDIA expanding open models across enterprise, robotics, physical AI.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local stacks key for privacy/cost. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
