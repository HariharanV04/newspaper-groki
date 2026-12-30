# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-30

---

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
