# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-29

---

## New / Stabilizing Infrastructure (Dec 29)

### Dexmal DM1-Flash (open Dec 28)
- **Type:** 5B vision-language-action robot foundation model on Qwen3.5-4B. Apache 2.0. Thinking (CoT) + non-thinking modes.
- **Role:** Practical open robot policy; 62.92% zero-shot success on 178 real tasks (~2.6x prior DM0.5) with similar time. Day-0 vLLM-Omni.
- **Status:** Weights on HF. Strong embodied open advance.

### Sand.ai MAGI-2 (weights Dec 28)
- **Type:** 482B total / ~27B active MoE for joint video + synchronized audio generation.
- **Role:** Open weights for text/image-to-video+audio at 540p/720p.
- **Status:** Inference code released. Major open generative video model.

### inclusionAI Ling-3.3-flash (refined)
- **Type:** 560B/25B-active native multimodal MoE. MIT. 1M context text/image/video.
- **Role:** AA Index 41 (up from 30); agentic gains, ~27% less output tokens, up to 2.75x long-context throughput.
- **Status:** HF/ModelScope, SGLang/vLLM. Multi-GPU self-host.

### Continuing / refined
- **Tencent Hy4.1-flash**: Trending; 220B/~12B-active multimodal, low-cost claims on office tasks.
- **HF trending (Dec 29)**: GLM-5.4 #1, TinyASR #2, Muse-Glimmer #3, Qwen4 #4; Ling-3.3-flash and Hy4.1 climbing. Strong Chinese open dominance.

[Prior sections from Dec 27 and earlier retained below for continuity.]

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
- **Role:** Large claimed jump on AA Intelligence Index (30 → 41, second among large opens); science scores roughly doubled; hallucination 34.7% → 20.8%; up to 2.75× long-context throughput.
- **Status:** Open weights on HF. Multi-GPU self-host; cheap via DeepInfra etc. Day-0 SGLang/vLLM. Major permissive open multimodal.

### Continuing / refined
- **Tencent Hy4.1-flash**: 220B/~12B-active multimodal MoE with large Engram tables, 1M context, strong OSWorld, INT4 + day-0 engines.
- **Fermion Neutrino-2**: Extreme compression (~4.8 GB) of 26.4B looped model; runs on 16 GB M5 Air.
- **Z.ai GLM-5.4**: Remains key as first open Loop Transformer flagship (~754B).
- **HF trending (Dec 27)**: Muse-Glimmer-1.5-30B #1, GLM-5.4 #2 rising, NemoChonk Nano #3, Qwen4 #4, DeepSeek V4.1 Flash #5. Strong GGUF activity; Neutrino-2 and Ling climbing.

[Prior sections from Dec 26 and earlier retained below for continuity.]
