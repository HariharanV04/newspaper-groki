# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-13

---

## New / Stabilizing Infrastructure (Dec 12-13)

### OpenAI GPT-6.3 Astra (Dec 11-12, 2026)
- **Type:** Proprietary frontier model. Native audio/video tokens. Persistent mode (>24h autonomous).
- **Role:** Strong coding (Terminal-Bench 4.1 67.3% at low cost), AA Index 64 (#2). 3x ChatGPT limits, same API pricing. Available in ChatGPT, Codex, API, GitHub Copilot.
- **Status:** Rolling out. System card Critical cyber / High bio/self-improve.

### ACE-Music-V1-Flash (Dec 12, 2026)
- **Type:** Local song generator. Qwen3.5-2B looped transformer. Runs on 8GB GPU.
- **Role:** Claims top on Artificial Analysis vocals. Prompt-to-song.
- **Status:** Open on Hugging Face. Rising in trending.

### thinkingmachines/Inkling-2-Mini-Base (Dec 11-12, 2026)
- **Type:** Pretrained base of Inkling 2 Mini (26.4B MoE). Apache-2.0, unaligned.
- **Role:** Foundation for character/post-training research. Text+image in.
- **Status:** Open on Hugging Face.

### SteelmanLabs/Dexter-1-0.8B (Dec 12, 2026)
- **Type:** Vision-language-action for computer use. 0.8B. MCP server included.
- **Role:** Watches screen video, executes mouse actions from instruction.
- **Status:** Open on Hugging Face.

### Cloudflare Clef 2 (Dec 11, 2026)
- **Type:** Decision model (Qwen4 MoE backbone, 65k context, 32 images). Apache 2.0.
- **Role:** Choice scoring with images/JSON. Faster/cheaper on Workers AI.
- **Status:** Hosted on Cloudflare Workers AI; weights open.

### Aleph Alpha Bienenelfe-Mini (Dec 12, 2026)
- **Type:** Small English-German MoE. All training stages published (Apache 2.0).
- **Role:** Research recipe testing. Not for production.
- **Status:** Multiple repos on Hugging Face.

### InclusionAI Ling-3.2-flash (recent)
- **Type:** 560B MoE (25B active), 1M context, multimodal.
- **Role:** Strong multi-step coding/engineering benchmarks.
- **Status:** Open on Hugging Face.

### Ai2 Molmo 3 (Dec 3 / details Dec 12)
- **Type:** Open 4B/8B VLMs with 3D spatial (depth, normals, grounding).
- **Role:** Beats larger APIs on internal 3D evals. Full open (data/code/datasets).
- **Status:** Apache 2.0 on Hugging Face.

### Qwen4-35B-A3B (ongoing as of Dec 13)
- Continues as clear #1 on HF trending with strong GGUF/FP8/uncensored activity. Multimodal MoE (~35B total / ~3B active), 1M context, Apache 2.0. Excellent local inference support.

[Prior entries from Dec 10-11 retained below for continuity. See git history for complete prior content.]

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

[Prior entries retained below for continuity. See git history for complete prior content.]
