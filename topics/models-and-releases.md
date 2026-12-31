# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-31

---

## New / Stabilizing Infrastructure (Dec 31)

### inclusionAI LLaDA3.0-Air-Preview (weights open Dec 30)
- **Type:** 125B total / 5.5B-active MoE vision-language model. MIT. Block-diffusion self-speculative decoding (parallel block drafting + single AR verification on same weights).
- **Role:** Strong open reasoning, coding, and tool-using VLM with claimed 2.4–3.3× speedups vs plain AR. Native 262K context (YaRN to ~1M). High author scores on AIME 2026, GPQA Diamond, Terminal-Bench.
- **Status:** Weights on HF (~233 GiB BF16). SGLang support. Preview — no quants yet in initial release.

### China Telecom Xing4.1-Flash (open Dec 30)
- **Type:** 285B total / 17B-active MoE for agentic coding and long-horizon tasks. Apache-2.0. Native 1M context. Trained on Huawei Ascend 910C.
- **Role:** Open large agentic coding model from domestic chip training stack.
- **Status:** Weights loadable via Transformers / SGLang / vLLM.

### OpenBMB MiniCPM-o 5.5 (refined)
- **Type:** 35B-A3B MoE full-duplex omni-modal agent. Apache-2.0. Continuous live video + audio while speaking, reasoning, and tool-calling.
- **Role:** Leading practical open full-duplex agent. Optimized for M4 iPad (~7.58 GiB). Strong day-0 omni serving support.
- **Status:** Weights + guides widely available. Rising hard on HF trending.

### Alibaba Qwen-Image-3.5 & Qwen-Audio-4
- **Qwen-Image-3.5:** API-only unified generation/editing with 100+ round consistency, multi-reference, mask/brush control, native transparency.
- **Qwen-Audio-4:** Real-time full-duplex Live voice + multi-language TTS/ASR upgrades.

### Continuing / refined
- **inclusionAI LLaDA3.0-Live**, **Sand.ai MAGI-2**, **Ling-3.3-flash**, **mobius-1-flash**, **Marlin series**, **Hy4.1-flash**, **GLM-5.4**, **Muse-Glimmer-1.5** remain strong open options.
- **HF trending (Dec 31)**: TinyASR #1, MiniCPM-o rising rapidly, MAGI-2 and Ling-3.3-flash solid. Chinese opens continue to dominate.

[Prior sections from Dec 30 and earlier retained below for continuity.]

## New / Stabilizing Infrastructure (Dec 30)

### OpenBMB MiniCPM-o 5.5 (weights open Dec 29)
- **Type:** 35B-A3B MoE full-duplex omni-modal agent. Apache-2.0. Continuous live video + audio perception while speaking, reasoning, and tool-calling (barge-in support).
- **Role:** Practical open full-duplex agent. Day-0 vLLM-Omni / SGLang-Omni / llama.cpp-omni. Runs on M4 iPad (~7.58 GiB). Strong author-reported Omni-StreamingEval / FDB scores.
- **Status:** Weights + guides on HF/ModelScope. First fully open full-duplex omni agent.

### inclusionAI LLaDA3.0-Live (open Dec 28-29)
- **Type:** Full-duplex speech-to-speech (zh/en). 7.9B MoE Thinker (1.3B active) + streaming encoder + Talker.
- **Role:** Listens while speaking; clean interruption (~990 ms). Top HF Daily Papers. Claims strong conversational quality.
- **Status:** ~22 GB weights on HF. Serving recipe available.

### Sand.ai MAGI-2 (weights open Dec 28)
- **Type:** 482B / ~27B-active MoE joint video + synchronized audio.
- **Role:** Open T2V/I2V/R2V at 540p/720p. Inference code released.
- **Status:** Major open generative video model. Higgsfield MAGI-2 Pro post-trained (weights soon).

### vLLM-SR mobius-1-flash & inclusionAI DT-OCR-1.0 & Simeron Marlin
- **mobius-1-flash:** Apache-2.0 looped Transformer decision model (text/image/video/PDF classification/extraction, calibrated confidence, low VRAM).
- **DT-OCR-1.0:** 0.8B Apache-2.0 document OCR (tables/formulas) from Qwen3.5.
- **Marlin-4B/9B:** Apache-2.0 recurrent KV memory on looped LMs. Efficient local long-context (Marlin-4B ~2.6 GB Q4).

### HF Diffusers 0.44.0 (Dec 29)
- Ideogram 4.6 dev editing, experimental `diffusers serve` HTTP CLI, quantization paths, hybrid parallelism.

### Continuing / refined
- **inclusionAI Ling-3.3-flash**: Still strong multimodal MoE (MIT).
- **Tencent Hy4.1-flash**: Trending efficient multimodal.
- **HF trending (Dec 30)**: TinyASR #1, GLM-5.4 #2, MAGI-2 and MiniCPM-o rising. Chinese opens dominate.

[Prior sections from Dec 29 and earlier retained below for continuity.]
