# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2027-01-01

---

## New / Stabilizing Infrastructure (Jan 1 / Dec 31)

### River AI River-1-Base (weights open Dec 31)
- **Type:** 2.66T total / 52.8B-active MoE base model. River Open Model License (commercial + fine-tuning OK). Native 1M context. Trained by 4 people in ~60 days on 2,304 GB300s (15.42T tokens).
- **Role:** Largest open downloadable model; claims strong performance vs higher-compute open peers. Raw base checkpoint.
- **Status:** Weights on HF (~5.32 TB BF16 shards). Datacenter-scale.

### Agnes AI Agnes 3.1 Pro & Flash (weights open Dec 31)
- **Type:** Multimodal MoEs (text/image/video, 1M ctx, tool calling, selectable thinking). Flash: Apache-2.0, ~42B/4.4B-active + host n-gram table. Pro: custom license, ~147B/8.3B-active + larger table (~198B total).
- **Role:** Practical open multimodal agents; Flash runnable on multi-GPU workstations. Strong maker coding/GPQA scores.
- **Status:** Weights on HF. Flash more accessible.

### xAI Grok 5 beta (announced Dec 31)
- **Type:** 1.8T looped transformer for engineering/coding/knowledge work. Trained on 100T tokens / 220k GPUs in 11 days.
- **Role:** Frontier closed/beta model claiming SpaceX/Tesla engineering leadership.
- **Status:** Beta release; not open weights.

### inclusionAI LLaDA3.0-Air-Preview (refined)
- **Type:** 124B/5.5B-active MIT VLM with self-speculative decoding (3.27× claimed speedup).
- **Role:** Strong open reasoning/coding/tool-use VLM with efficiency gains.
- **Status:** Weights on HF (~233 GiB). SGLang support. High author benchmarks.

### Continuing / refined
- **Sand.ai MAGI-2**, **China Telecom Xing4.1-Flash**, **OpenBMB MiniCPM-o 5.5**, **Qwen-Audio-4**, **Kimi K3.2 Flash** remain strong. HF trending led by Neutrino-2, MiniCPM-o, Qwen4 variants, Muse-Glimmer, MAGI-2. 748 new models on Dec 31.

[Prior sections from Dec 31 and earlier retained below for continuity.]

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
