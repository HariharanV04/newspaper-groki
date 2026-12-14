# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-14

---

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

### Qwen4-35B-A3B (ongoing as of Dec 14)
- Continues as clear #1 on HF trending with strong GGUF/FP8/Basalt/QAT/uncensored activity. Multimodal MoE (~35B total / ~3B active), 1M context, Apache 2.0. Excellent local inference support. Direct3D-v3 and other specialized models rising.

[Prior entries from Dec 12-13 retained below for continuity. See git history for complete prior content.]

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

[Prior entries from Dec 10-11 retained below for continuity. See git history for complete prior content.]
