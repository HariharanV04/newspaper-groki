# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-10

---

## New / Stabilizing Infrastructure (Dec 9-10)

### Sophon-Realtime-v2-29B (Dec 9, 2026)
- **Type:** Full-duplex audio / voice model (29B). Apache-2.0. 4-bit variant available.
- **Role:** Single checkpoint serves as both speaking "anchor" (clause-by-clause) and private reasoning "executive producer". Practical for real-time conversational agents.
- **Status:** Open weights on Hugging Face. High Daily Papers visibility.

### ZGCM-1.5-27B (Dec 9, 2026)
- **Type:** Multimodal agent post-trained from Qwen3.8-27B. Apache-2.0.
- **Role:** Full open release (weights + training data + code). Strong multimodal agent capabilities.
- **Status:** On Hugging Face. Daily Papers #1 at time of release.

### Kairos 3.2 (Dec 9, 2026)
- **Type:** Open foundation world-action model for physical agents / robotics.
- **Role:** Pretrained on 200k hours egocentric human video + hierarchical actions. Tops multiple embodied benchmarks with zero-shot + in-context learning. Real-time on-device.
- **Status:** Weights and code open on GitHub and Hugging Face.

### Meta Universal Brain Model (Dec 9, 2026)
- **Type:** Unified encoder for five neuroimaging modalities. Multiple sizes (1.6M–85M). CC BY-NC.
- **Role:** Pretrained on 113k hours. Tops NeuralBench across devices. Useful for brain-signal foundation work.
- **Status:** Weights on Hugging Face.

### MiniCPM5-15B-A2.5B (Dec 8-9, 2026)
- **Type:** Native on-device agentic foundation model (~15B / 2.5B active class).
- **Role:** First on-device model to reach gold-medal standard on IMO and CMO. Strong tool use, coding, and multi-step workflows. Practical for local agents.
- **Status:** Open weights with day-0 support across vLLM, SGLang, llama.cpp, Ollama, HF. Rising rapidly on trending.

### Molmo3-8B (Dec 9, 2026)
- **Type:** Multimodal VLM with spatial reasoning and 3D grounding (OLMo-based).
- **Role:** Excels at locating objects in cluttered scenes and spatial understanding.
- **Status:** Open on Hugging Face with safetensors.

### Qwen4-35B-A3B (ongoing as of Dec 10)
- Continues as clear #1 on HF trending with strong GGUF/FP8/uncensored activity. Multimodal MoE (~35B total / ~3B active), 1M context, Apache 2.0. Excellent local inference support.

## New / Stabilizing Infrastructure (Dec 8-9)

### OmAI VLX-Decide (Dec 8, 2026)
- **Type:** Edge-native multimodal model for physical AI (perception → decision → action). Completes VLX matrix. 27B and 2B variants.
- **Role:** Direct-scoring design reduces edge decision latency from >2000ms to 97ms. 27B tops MADI benchmark at 85.9 (vs Gemini 3.8 Flash 70.4); Decision Index 75.1. Practical for robots, drones, cameras, AI PCs.
- **Status:** Open weights on Hugging Face and GitHub (om-ai-lab). Online demo platform available.

### Ai2 SPECTER3 (Dec 8, 2026)
- **Type:** Family of scientific and patent embedding models (270M, 0.6B, 4B dense Matryoshka; late-interaction retriever). Apache 2.0.
- **Role:** Trained on SPECTER-Bench; beats SPECTER2 on scientific/patent tasks. Whole-paper reading support.
- **Status:** Ungated weights on Hugging Face (allenai/specter3-*). Self-hosted.

### NVIDIA Nemotron-Cascade (NeurIPS 2026 Best Paper, ongoing)
- **Type:** Open reasoning models (8B/14B). Trained with sequential domain-wise Cascade RL (SFT → RLHF → IF → Math → Code → SWE).
- **Role:** 14B-Thinking outperforms 671B DeepSeek-R1-0528 on LiveCodeBench; reaches IOI 2025 silver-medal performance. Strong coding/reasoning.
- **Status:** Checkpoints and stage datasets on Hugging Face. Open. Best Paper award at NeurIPS 2026.

### NVIDIA Nemotron-Labs-Sigma (Dec 7-8)
- **Type:** 8B continuous diffusion / non-autoregressive text model. First in class on HF built on Nemotron tools.
- **Role:** Generates blocks of text from noise in parallel (>16 tokens per pass on math/coding). High downloads (40k+).
- **Status:** Open weights on Hugging Face.

### Spirit AI Spirit v1.8 (Dec 7-8, 2026)
- **Type:** Open-source embodied / Vision-Language-Action foundation model for robotics.
- **Role:** Superior data efficiency — lower prediction error with 500 hours pretraining than prior v1.5 with 5,000 hours. Moz1: 40.4% zero-shot success on 970 trials (66 unseen scenarios). Franka: 66.2%.
- **Status:** Weights on HF (Spirit-v1.8-Moz1 base, Spirit-v1.8-Franka fine-tuned). Code and tools on GitHub.

### Amazon Ergo (ongoing)
- Remains high on trending. Largest US open-weight model (1.1T / 55B active MoE, 1M context) for coding and agents.

## New / Stabilizing Infrastructure (Dec 7-8)

### Cohere Transcribe 2 & Transcribe 2 Nano (Dec 7, 2026)
- **Type:** Open-weight automatic speech recognition (ASR). Transcribe 2: 2B parameters; Nano: 450M. Apache 2.0. 14 languages (incl. French, Arabic, Mandarin, Japanese).
- **Role:** Highest-ranked open model on HF Open ASR Leaderboard (English ~4.39% WER on 7 datasets). Adds word-level timestamps, automatic language detection, verbatim or clean transcripts. Strong throughput (thousands x real-time). Nano for consumer/edge devices.
- **Status:** Weights on Hugging Face. Day-0 support in Transformers (cohere_asr_v2) and vLLM. Available via Cohere API/Model Vault. Demo Space.

### Microsoft Research Asia Freehand (Dec 7)
- **Type:** Minimalist agent harness. Single bash interface + self-editable transcript memory + per-turn resource meter. ~200 words of instructions.
- **Role:** Outperforms official Codex, Claude Code, and Gemini CLI harnesses by ~5.1% average on 5 benchmarks with frontier models, while cutting cost by ~49%.
- **Status:** MIT-licensed on GitHub (microsoft/FreeHand) and PyPI. Paper on arXiv.

*Note: Full historical entries remain below this refined top section. Older items are retained for continuity and marked as ongoing where still relevant. See git history for complete prior content.*
