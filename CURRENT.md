# Current AI Briefing

**Last updated:** 2026-12-10

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Dec 9 - Dec 10)
- **Sophon-Realtime-v2-29B** (Adventists.ai): 29B full-duplex audio model under Apache-2.0. Single checkpoint acts as both speaker (clause-by-clause) and private reasoning stream. 4-bit sister model fits 32 GB. High on HF Daily Papers.
- **ZGCM-1.5-27B** (Zhongguancun Academy / Institute): Multimodal agent post-trained from Qwen3.8-27B (Apache-2.0). Weights, training data, and code all released. Strong Daily Papers performance.
- **Kairos 3.2** (ACE ROBOTICS): Open-source foundation world-action model for physical agents. Pretrained on 200,000 hours of egocentric human video + 2.29B hierarchical action instructions. Tops five embodied-intelligence benchmarks (e.g. LIBERO-Plus 96.5%, RoboTwin 91.3%). Zero-shot + in-context learning. Real-time on-device. GitHub + HF.
- **Meta Universal Brain Model**: Single transformer encoder for five neuroimaging modalities (EEG, MEG, intracranial EEG, fMRI, fNIRS). Pretrained on 113,000 hours from >35,000 individuals. Four sizes (1.6M to 85M). Tops NeuralBench on every device. CC BY-NC on HF.
- **MiniCPM5-15B-A2.5B** (ModelBest + OpenBMB): Native on-device agentic foundation model. First on-device model to reach gold-medal standard on both IMO and CMO (123/126 on CMO finals). Strong general agentic + coding capability. Day-0 support in vLLM, SGLang, llama.cpp, Ollama, HF. Rapidly rising on trending.
- **Molmo3-8B** (Ai2): Multimodal model with spatial reasoning and 3D grounding (built on OLMo). Strong for cluttered scene understanding and object localization.
- **Black Forest Labs FLUNG 8B**: Language flow transformer (non-autoregressive). Drafts 128 tokens at once from noise and refines in parallel. ~7.9B params. CC BY-NC 4.0 research release. Competitive on GSM8K/HumanEval/MATH.
- **Others**: Google DeepMind Magenta RealTime 3 (2.3B, trending), InternLM updated MIT 35B MoE (3B active), Cohere Transcribe 2.0 (Apache ASR, top open on HF Open ASR Leaderboard), Muse Ember 1.1 (Meta efficiency update, free until Dec 15).

### Hugging Face trending (as of Dec 10, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1 with massive velocity
2. unsloth/Qwen4-35B-A3B-GGUF and other quantized variants (AtomicChat uncensored, ISTA-DASLab GSQ, FP8, etc.)
3. Amazon-FMR/Ergo
4. baidu/Unlimited-SVG
5. openbmb/MiniCPM5-15B-A2.5B (rising fast)
6. CohereLabs/cohere-transcribe-2.0
(Strong Qwen4 dominance continues; quantized and agentic variants drive downloads.)

Chinese labs + efficient multimodal/quantized models continue to lead trending. Day-0 inference support excellent.

## Hugging Face & Ecosystem Updates
- New open releases: Sophon full-duplex, ZGCM multimodal agent, Kairos 3.2 robotics world-action, Meta brain encoder, MiniCPM5 on-device math/agent, Molmo3 spatial VLM.
- Qwen4-35B-A3B and variants continue to dominate trending and downloads.
- SPECTER3 scientific embeddings and Transcribe 2 ASR remain highly relevant.
- Transformers and major inference engines show strong day-0 support for recent opens.

## Research (recent arXiv / HF Papers ~Dec 9-10 focus)
- **LOrE** (Learning to Orchestrate Exploration): Training LMs to manage parallel workers for hard reasoning. Qwen3.5-9B improves from 11.1 to 34.2 on TCSBench (research-level proofs); larger models see even bigger gains. Midtraining on synthetic orchestration + multi-turn RL.
- AmphionLive: Open full-duplex voice interaction agent with concurrent speaking/listening/tool use.
- Ongoing: Agent memory evaluation (recall-eval), scientific retrieval systems, non-autoregressive generation (FLUNG/Sigma style), robotics data efficiency and world-action models, self-improving agents, efficient long-context methods.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 10 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell. Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter.
- Lightning AI: Free studios + credits (up to ~50 GPU hours on T4 + free Studio).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio, OpenRouter free models, NVIDIA NIM/Build free endpoints, Paperspace limited, SageMaker Studio Lab limited, ModelScope free quotas.
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for Qwen4-35B-A3B, MiniCPM5, Transcribe 2, SPECTER3, Kairos 3.2, etc.

**Hosting & tools:**
- Open weights: Qwen4 family, MiniCPM5, Kairos 3.2, Sophon, ZGCM, SPECTER3, Transcribe 2, Molmo3, Ergo, etc.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Cline, Freehand (minimal), multi-agent frameworks.

## Trending Themes
- Efficient open multimodal MoEs: Qwen4-35B-A3B continues to dominate HF trending and local deployment.
- On-device and agentic models hitting high bars: MiniCPM5 reaches IMO/CMO gold while remaining practical for local agents.
- Robotics world-action models from egocentric human data: Kairos 3.2 open and strong on embodied benchmarks.
- Full-duplex and multimodal interaction: Sophon audio, AmphionLive, Molmo3 spatial.
- Non-autoregressive generation: FLUNG and NVIDIA Sigma continue to explore parallel text generation.
- Scientific and specialized embeddings/encoders: SPECTER3 and Meta Universal Brain Model.
- Free/low-cost compute stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical.
- Always independently verify benchmarks, licenses (esp. NC for some research models), VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
