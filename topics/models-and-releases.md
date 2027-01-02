# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2027-01-02

---

## New / Stabilizing Infrastructure (Jan 2 / Jan 1)

### Arcee AI Neo-Flash-Base & Neo-Lite-Base (weights open Jan 1)
- **Type:** Ultra-sparse looped MoE base models under OpenMDW 1.1. Neo-Flash-Base: 426B total, ~7.04B active per pass (~13.19B with looping), middle 24 layers ×3 (effective ~96 depth), 18T tokens, 512K ctx. Neo-Lite-Base: 206B total / 4.07B active, 65T tokens (largest reported open training budget), 512K ctx.
- **Role:** Second-generation open bases aimed at agentic coding and long-context research. Extreme sparsity (128–144×). Raw bases — not instruction-tuned.
- **Status:** Weights on HF. Multi-GPU / server scale (hundreds of GB BF16). Post-trained versions coming.

### River AI River-1-Base (weights open Dec 31)
- **Type:** 2.66T total / 52.8B-active MoE base model. River Open Model License (commercial + fine-tuning OK). Native 1M context. Trained by 4 people in ~60 days on 2,304 GB300s (15.42T tokens).
- **Role:** Largest open downloadable model; claims strong performance vs higher-compute open peers. Raw base checkpoint.
- **Status:** Weights on HF (~5.32 TB BF16 shards). Datacenter-scale.

### Agnes AI Agnes 3.1 Pro & Flash (weights open Dec 31)
- **Type:** Multimodal MoEs (text/image/video, 1M ctx, tool calling, selectable thinking). Flash: Apache-2.0, more practical. Pro: custom license, larger.
- **Role:** Practical open multimodal agents; Flash runnable on multi-GPU workstations.
- **Status:** Weights on HF.

### xAI Grok 5 beta (announced Dec 31)
- **Type:** 1.8T looped transformer for engineering/coding/knowledge work. Trained on 100T tokens / 220k GPUs in 11 days.
- **Role:** Frontier closed/beta model claiming specialized technical leadership.
- **Status:** Beta release; not open weights.

### Continuing / refined
- **inclusionAI LLaDA3.0-Air-Preview**, **Sand.ai MAGI-2**, **China Telecom Xing4.1-Flash**, **OpenBMB MiniCPM-o 5.5**, **Qwen variants**, **Neutrino-2** remain strong. HF trending led by large sparse MoEs, omni agents, and video models.

[Prior sections from Jan 1 and earlier retained below for continuity.]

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
