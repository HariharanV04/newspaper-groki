# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-11

---

## New / Stabilizing Infrastructure (Dec 10-11)

### Zyphra ZAYA1.5-8B-Diffusion (Dec 10, 2026)
- **Type:** Self-speculative diffusion language model. Apache 2.0. 8.8B total / 1.3B active.
- **Role:** 61.1% SWE-bench Verified (level with much larger models); 49.5% avg across 16 evals. Up to 2.1× faster decoding; >25k tokens/sec on B200. Practical for local and subagent use.
- **Status:** Open weights on Hugging Face. Day-0 vLLM support.

### Theta (WeightSpace Labs, Dec 10, 2026)
- **Type:** Foundation model of neural-network weights. 3B transformer autoencoder (plus 200M/1B variants).
- **Role:** Trained on 50k curated HF models. Tokenizes weights, 2× compression into latent space. Reconstructs unseen models (ResNet-18, ViT-S, small GPT-2-style) with high fidelity after refinement.
- **Status:** Open on Hugging Face and GitHub. First of its kind for weight-space modeling.

### Liquid AI LFM3 (Dec 10, 2026)
- **Type:** Six open 2B-class multimodal models from one ~1.7B backbone.
- **Role:** Edge-focused (phones, laptops, robots). Covers text/tools/agents, vision, speech, omni, classification. Text model beats larger Qwen3.5-9B on average. Speech codec 87× realtime on one CPU thread.
- **Status:** Full collection on HF with GGUF/MLX/ONNX/FP8/NVFP4. Technical report released.

### Nanbeige4.3-3B (Dec 10, 2026)
- **Type:** Dense 3B looped transformer. Apache 2.0. 524k context.
- **Role:** Tops open-weight models under 20B on Artificial Analysis Intelligence Index (score 15). Strong self-reported coding/reasoning scores. Non-thinking mode for latency.
- **Status:** Open weights on Hugging Face. Rising on trending.

### Kakao Kanana-2-o-1.3b (Dec 11, 2026)
- **Type:** On-device omnimodal (text + image + audio) 1.3B.
- **Role:** Strong Korean multimodal performance. Commercial-friendly license. 4-bit + draft variants for phones.
- **Status:** Open on Hugging Face.

### FreeGround (Dec 10, 2026)
- **Type:** Multimodal model for continuous 3D free-space grounding (Amazon/CMU/MIT).
- **Role:** +22 pts over GPT-6 Astra with tools on free-space grounding. New SOTA among RGB-only methods on ScanRefer.
- **Status:** Paper and data pipeline on Hugging Face.

### Qwen4-35B-A3B (ongoing as of Dec 11)
- Continues as clear #1 on HF trending with strong GGUF/FP8/uncensored activity. Multimodal MoE (~35B total / ~3B active), 1M context, Apache 2.0. Excellent local inference support.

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

[Prior entries retained below for continuity. See git history for complete prior content.]
