# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-16

---

## New / Stabilizing Infrastructure (Dec 15-16)

### DeepSeek-V4.1-Flash-1214 (Dec 14+, dominating Dec 16)
- **Type:** Open multimodal MoE (image-text-to-text). MIT license. ~763B total, 1M context.
- **Role:** Strong coding/agent gains (Terminal-Bench 4.1 ~61.1). Gravity well on HF.
- **Status:** Official weights + Unsloth Dynamic 3.0 GGUF + EXL3 3bpw (dual RTX PRO 6000 optimized, host RAM pin). Day-0 local support.

### NVIDIA Nemotron 3.5 Decision (Dec 15)
- **Type:** Open 8B decision model (probabilities, not text). OpenMDW 1.1.
- **Role:** Fast agent option scoring (~18ms on RTX PRO 6000). Fast/accurate modes. For routing/safety.
- **Status:** On HF (NVFP4/BF16), OpenRouter, NIM, vLLM.

### Google Gemini Decision 2 & Lyria 4 (Dec 15)
- **Type:** Frontier decision model (multimodal probabilities); music generation/editing model (plan-then-generate, section edits).
- **Role:** Decision for structured judgments; Lyria for creative audio with control.
- **Status:** Live in Gemini API / AI Studio / Flow / YouTube. Decision ~$0.10/1M in.

### Kreflux-Reward-9B (Dec 15)
- **Type:** Scalar reward model on Qwen3.5-9B (vision stripped). Apache-2.0.
- **Role:** Single-pass preference scoring. Strong RewardBench gains (factuality/safety).
- **Status:** Open on HF. Fits 24GB.

### Phonon TTS (Gradium) & SLM4ALL-v1 (Dec 15)
- **Type:** Tiny open TTS (4.5M–13M, edge/microcontroller); 135M Llama-compatible edge model.
- **Role:** Real-time on Pi; fast local inference.
- **Status:** Open on HF.

### Diffusers.js & Mistral Crashstral (Dec 15)
- **Type:** Browser WebGPU diffusion library; vehicle crash physics model.
- **Role:** Client-side gen; sim acceleration (far fewer samples needed).
- **Status:** Open source / open weights.

### Qwen4-35B-A3B (ongoing as of Dec 16)
- Continues high on HF trending (#2) with uncensored/GGUF/quant variants. Multimodal MoE (~35B / ~3B active), 1M context, Apache 2.0. Excellent local support.

[Prior entries from Dec 13-14 retained below for continuity. See git history for complete prior content.]

## New / Stabilizing Infrastructure (Dec 13-14)

### OpenAI GPT-6.3 Astra (continuing, Dec 11+)
- **Type:** Proprietary frontier model. Native audio/video tokens. Persistent mode (>24h autonomous).
- **Role:** Strong coding (Terminal-Bench 4.1 67.3% at low cost), high Agent Arena / BenchLeader (~84.9). 3x ChatGPT limits, same API pricing. Available in ChatGPT, Codex, API, GitHub Copilot, Amp, Perplexity.
- **Status:** Widely rolling out / adopted. System card Critical cyber / High bio/self-improve.

### UkisAI Swift-Qwen4-35B-A3B-Basalt (Dec 13)
- **Type:** Single-file packs of reasoning-efficient Qwen4-35B-A3B fork for Blackwell (sm_120). Includes MTP + DFlash drafter.
- **Role:** NVFP4 34GB fits experts on 32GB cards; claims fewer thinking tokens + better Terminal-Bench. Apache-2.0.
- **Status:** Open on Hugging Face. GGUF also available.

### QUASAR-QAT Qwen4-35B-A3B-GGUF (Dec 13)
- **Type:** Quantization-aware-training GGUFs of Qwen4-35B-A3B. Standard GGML.
- **Role:** Q4_K_M claims BF16-level GPQA and better AIME. Multiple sizes (14GB+). Apache-2.0.
- **Status:** Open on Hugging Face. Claims independent of post-training rounding.

### Ai2 MolmoAct2 (Dec 13)
- **Type:** Open robot action reasoning model + 720h dual-arm dataset.
- **Role:** Strong embodied reasoning (63.8% avg on 13 benchmarks). Full open.
- **Status:** Weights, code, datasets on Hugging Face.

### Shanghai ETA0-27B (Dec 13)
- **Type:** Open robot arm control (look-think-act-check) based on Qwen3.8-27B. Apache 2.0.
- **Role:** ~80% valid sim success. Compressed version on RTX 5090. Issues simple commands.
- **Status:** Open on Hugging Face + GitHub OpenETA.

### Aleph Alpha Bienenelfe-Mini post-training (Dec 12-13)
- **Type:** English-German research MoE (~11.9B / 0.65B active). All stages open.
- **Role:** Research recipe testing. Apache 2.0.
- **Status:** Checkpoints (base/SFT/RL) on Hugging Face.

### mrfakename/overtone (Dec 13)
- **Type:** Small (18-30M) audio restorer (MP3/AAC → 48kHz stereo). Flow-matching.
- **Role:** Runs on laptop/CPU. Experimental. Apache-2.0.
- **Status:** Open on Hugging Face + demo Space.

### Google Magenta Realtime 3 / Nano Banana 3 / MoGe (Dec 13-14)
- **Type:** Audio-to-audio (Magenta Realtime 3, CC-BY), image (Nano Banana 3), depth estimation (MoGe-2/3).
- **Role:** Open releases on Hugging Face.
- **Status:** Available on HF.

[Prior entries from Dec 12-13 retained below for continuity. See git history for complete prior content.]
