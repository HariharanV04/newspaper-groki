# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-27

---

## New / Stabilizing Infrastructure (Dec 27)

### OpenMOSS ETA-RL-27B (open Dec 26)
- **Type:** 27B multimodal robot agent fine-tuned from Qwen3.8-27B purely via end-to-end RL from verifiable rewards (RLVR), zero human demos. Hybrid (48 GDN linear + 16 full attention), 262k context.
- **Role:** Embodied agent that reads multi-view RGB/RGB-D + robot state and issues Clean MCP commands inside open coding harnesses. Strong reported gains: 79.27% Full-Bench, 76% OOD VLABench (vs ~24% base). Sim-to-real transfer claims.
- **Status:** Full BF16 (~55 GB) Apache 2.0 on HF. Companion DSpine draft for speculative decoding. Practical open robotics agent advance.

### Japan NII llm-jp-4.2-8b-thinking (Dec 25)
- **Type:** Dense ~8.59B (32 layers, 65k context) from same base as LLM-jp-4.1 8B. Expanded SFT/DPO + first RL (math, programming, bugs).
- **Role:** Japanese-strong reasoning model; five-area score 55.45 → 67.14, beats prior 33B and roughly matches Qwen3.5-9B. Portions of post-training data released.
- **Status:** Apache 2.0 on HF. FP8, GGUF (Q4_K_M ~5.5 GB), EAGLE3 draft. Excellent local option.

### inclusionAI Ling-3.3-flash (continued, open ~Dec 24-26)
- **Type:** Native multimodal MoE, 560B total / 25B active (same scale as prior). MIT. 1M context, text/image/video.
- **Role:** Large claimed jump on AA Intelligence Index (30 → 41, second among large opens); science scores roughly doubled; hallucination 34.7% → 20.8%; up to 2.75	imes long-context throughput.
- **Status:** Open weights on HF. Multi-GPU self-host; cheap via DeepInfra etc. Day-0 SGLang/vLLM. Major permissive open multimodal.

### Continuing / refined
- **Tencent Hy4.1-flash**: 220B/~12B-active multimodal MoE with large Engram tables, 1M context, strong OSWorld, INT4 + day-0 engines.
- **Fermion Neutrino-2**: Extreme compression (~4.8 GB) of 26.4B looped model; runs on 16 GB M5 Air.
- **Z.ai GLM-5.4**: Remains key as first open Loop Transformer flagship (~754B).
- **HF trending (Dec 27)**: Muse-Glimmer-1.5-30B #1, GLM-5.4 #2 rising, NemoChonk Nano #3, Qwen4 #4, DeepSeek V4.1 Flash #5. Strong GGUF activity; Neutrino-2 and Ling climbing.

[Prior sections from Dec 26 and earlier retained below for continuity.]

## New / Stabilizing Infrastructure (Dec 26)

### inclusionAI / Ant Group Ling-3.3-flash (open ~Dec 24-25)
- **Type:** Native multimodal MoE, 560B total / 25B active (same scale as Ling-3.2-flash). MIT license. 1M-token context, text + image + video.
- **Role:** Strong claimed gains on Artificial Analysis Intelligence Index (~30 → 41, second among large opens); better science scores, lower hallucination. Practical large open multimodal under permissive license.
- **Status:** Open weights on HF. Multi-GPU for self-host; available via providers like DeepInfra at low cost. Day-one availability.

### Tencent Hy4.1-flash (open ~Dec 23-24)
- **Type:** 220B MoE (~12B active, large Engram n-gram tables ~63.5B). Hybrid attention (IndexPool + sliding windows). Multimodal, 1M context.
- **Role:** Agentic/office/frontend tasks; strong reported OSWorld (~74.9% success). Efficient active parameters.
- **Status:** BF16 + INT4 on HF/ModelScope/AtomGit under custom Tencent Hy license. Day-0 vLLM and SGLang support.

### Fermion Research Neutrino-2 (Dec 23-25)
- **Type:** Extreme compression of 26.4B looped Inkling-2-Mini to ~4.80-4.84 GB (sub-2-bit).
- **Role:** Practical local looped reasoning on consumer hardware (e.g. 16GB M5 MacBook Air). Optional decoder boosts throughput.
- **Status:** Weights on HF. Demonstrates compression advances for looped models.

### Continuing / refined
- **Z.ai GLM-5.4**: Remains key as first open Loop Transformer flagship (~754B, looped depth, 1M context, vision). Strong community interest and engine support.
- **HF trending (Dec 26)**: Muse-Glimmer-1.5-30B #1, NemoChonk Nano high, GLM-5.4 rising rapidly, Neutrino-2 climbing, strong GGUF activity for major models.

[Prior sections from Dec 24 and earlier retained below for continuity.]
