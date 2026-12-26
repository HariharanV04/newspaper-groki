# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-26

---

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

## New / Stabilizing Infrastructure (Dec 24)

### Z.ai / Zhipu GLM-5.4 (open weights Dec 23)
- **Type:** First flagship Loop Transformer. ~754B parameters. Middle 28 layers loop twice (78 distinct → 106 effective layer passes) with gated progressive updates, hybrid KV, index reuse. Sparse MoE elements.
- **Role:** Generalized Coding — code as foundation for wider tasks. Claims intelligence of 2T–3T models. 1M context, vision/video input, strong long-horizon agentic/coding potential.
- **Status:** Open weights on HF (zai-org/GLM-5.4; MXFP8 ~780GB, BF16 ~1.5TB). Day-0 SGLang, vLLM, TokenSpeed, Transformers. API available. License: other (review commercial/revenue terms). Technical report arXiv 2602.15763.

### NVIDIA Nemotron-Labs Dory2.0-4B (Dec 22)
- **Type:** 4B looped hybrid (Gated DeltaProduct + attention). Shared 24-layer recurrent block runs 1–4 times for elastic compute.
- **Role:** Accuracy scales with loops (NVIDIA: AIME25 74.8→94.6, SWE-bench Verified 47.1→65.5). Fewer tokens at higher loops. 256K context. Self-speculative possible.
- **Status:** Open weights (BF16, NVFP4, GGUF) under OpenMDW-1.1 on HF. Good for local reasoning experiments.

### Other recent HF notes
- Meta CoWTracker2 (sparse point tracker), Telegram TinyASR (on-device multilingual), SenseNova-Decision-4B, Agent-Venus family.

### Hugging Face Trending Update (as of Dec 24)
- GLM-5.4 rising rapidly (new open weights).
- NemoChonk Nano/Flash, Muse Glimmer, DeepSeek V4.1 Flash, Qwen4, Dory2.0 quantizations remain high.

[Prior sections from Dec 23 and earlier retained below for continuity.]

## New / Stabilizing Infrastructure (Dec 23)

### Moonshot AI Kimi K3.2 Flash (Dec 22)
- **Type:** First Flash-series model — smaller, faster, lower-cost everyday model with 1M context and native image/video input.
- **Role:** High-volume document processing, extraction, classification, real-time assistants, and efficient sub-agents under the stronger K3.1 Pro. Optimized for Chinese domestic chips (Huawei Ascend 950DT, Alibaba T-Head Zhenwu) with no quality loss.
- **Status:** Rolling out to Kimi Work/Code/app. API + open weights in coming weeks. Pricing ~$0.30/M input, $1.20/M output.

### Ant Group Ichnia-base (Dec 22)
- **Type:** 35B MoE (256 experts, 8 active → ~3B active) trained for research-loop agents.
- **Role:** Strong reported scores on BrowseComp, HLE (tools), DeepSearchQA among models under 40B.
- **Status:** Weights on Hugging Face (AQ-MedAI/Ichnia).

### Apple FLiTo (paper update)
- **Type:** One-step image-to-3D generator.
- **Role:** Gained official paper + ICLR 2027 listing; checkpoints from mid-December continue trending.
- **Status:** On HF (apple/FLiTo).

### Google GNM v4
- **Type:** Generative anthropometric human model (now full body).
- **Role:** Identity, expression, pose controls plus eyes/teeth/tongue. Apache.
- **Status:** On HF.

### Liquid AI LFM3-1.7B DFlash2
- **Type:** Speculative draft models for faster on-device decoding.
- **Role:** Up to 4.5× speedup on quantized edge models.
- **Status:** Weights public on HF.

### Hugging Face Trending Update (as of Dec 23)
1. mistralai/NemoChonk-Nano-95B-A7B-Preview
2. meta-models/Muse-Glimmer-1.5-30B
3. deepseek-ai/DeepSeek-V4.1-Flash-1214
4. Qwen/Qwen4-35B-A3B
5. nvidia/Nemotron-Labs-Cascade-3-30B-A3B
- NemoChonk Flash, FLiTo, LoyalAI, Unsloth GGUFs also high.

[Prior sections from Dec 22 and earlier retained below for continuity.]

## New / Stabilizing Infrastructure (Dec 22)

### OpenAI GPT-Ada (Dec 21)
- **Type:** Frontier model via new Voyager program. Specialized for complex engineering and scientific tasks.
- **Role:** Chip design (RISC-V CPU cores ~5x faster in simulations vs reference, >2x prior Astra uplift); large-scale coding (375k-line JS engine from one prompt); physics advances (M-theory accelerating-universe models, full Standard Model simulation).
- **Status:** Available through Voyager program. Not open weights.

### Anthropic Claude Opus 5.6 and Sonnet 5.6 (Dec 21-22)
- **Type:** Frontier models with improved coding, visual/spatial reasoning, and computer use. Same pricing as prior versions.
- **Role:** Stronger agentic and 3D/spatial capabilities. New safeguards route some high-risk requests (e.g. capabilities research) to older models; tested "speed limit" pause. Discussion/backlash on restrictions.
- **Status:** Released via Anthropic API / Claude.ai.

### TaichuAI ZDTaichu5.1-4B (Dec 21)
- **Type:** Open 4B multimodal embodied foundation model (text/image/video → reasoning/plans/executable Python for robots). Qwen3.5-4B + C-RADIOv4-H.
- **Role:** Physical-world understanding and long-horizon robot control. Strong spatial/embodied benchmark gains vs larger prior model.
- **Status:** Fully open on Hugging Face and ModelScope. Code on GitHub.

### Kimi K3.2 Flash (Dec 22)
- **Type:** Small low-cost model from Moonshot/Kimi. $0.30/M input, 1M context.
- **Role:** Efficient general/reasoning model. AA Intelligence Index 43 (above median). Open weights forthcoming.
- **Status:** Released; weights coming.

### Hugging Face Trending Update (as of Dec 22)
- DeepSeek-V4.1-Flash-1214 remains #1 (Together AI low-price availability, MIT, strong packaging).
- Muse Glimmer 1.5, NemoChonk Nano/Flash, Qwen4 variants, NVIDIA Cascade-3 continue strong.

[Prior sections from Dec 21 and earlier retained below for continuity.]
