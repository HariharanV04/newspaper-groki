# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-07

---

## New / Stabilizing Infrastructure (Dec 6-7)

### Black Forest Labs FLUNG 8B (Dec 4-6, 2026) — continued attention
- **Type:** Language flow model (variational flow matching). First text model from the FLUX team. Trained from scratch on ~1T open-source tokens. 7.9B params (9.0B with embeddings). Qwen3 tokenizer.
- **Role:** Non-autoregressive generation via parallel refinement of 128-token blocks (drafts as noise, refines in parallel). ~4.8 tokens/fwd default (up to 6.5 with early stop/32 steps). Competitive with open discrete diffusion on math, code, instruction following. Distillable for up to 13x speedup vs full model. Better parallel decoding quality retention than discrete diffusion at matched scale.
- **Status:** Weights on HF (black-forest-labs/flung-8b). CC BY-NC 4.0 (non-commercial research artifact). Paper on arXiv ("Towards Training Your Language Flow Model from Scratch", 2612.06003). Live Space demo available. Research-oriented; not for production. Gaining discussion as viable alternative paradigm.

### Ai2 DR Tulu 2 (Dec 1, ongoing)
- **Type:** Fully open deep research agent. DR-Tulu2-4B (4B params, no distillation, RL from Qwen3.5-4B). 128k context, up to 150 tool calls. Built with DR-Anything for simulated environments.
- **Role:** SOTA among open DR agents on 9/10 benchmarks. +9.7 pts avg over Tongyi DeepResearch (+ summarizer) across web/finance/science. Beats larger Nemotron-based agent by >8 pts. Within 0.9 of Qwen3.5-397B on average. Trained in simulated environments with no observed sim-to-real gap. Costs ~$17 vs thousands on live APIs.
- **Status:** Weights, code, simulated environments, tech report fully released (HF/GitHub). Full reproducibility for researchers. Apache-friendly.

### Qwen4-35B-A3B (Alibaba / Qwen, Dec 3-4, ongoing as of Dec 7)
- **Type:** First open-weight model in the Qwen4 series. Native multimodal Mixture-of-Experts (35B total / ~3B active parameters per token), 1,048,576-token context. Supports text, image, and video inputs. Apache 2.0.
- **Role:** Efficient high-capability multimodal reasoning and long-context work. Designed for deployment trade-offs around memory, latency, and capability. Early community feedback strong; GGUF and FP8 variants available. Still #1 on HF trending.
- **Status:** Weights on Hugging Face. Day-1 support in Transformers, llama.cpp, Ollama, and vLLM. FP8 quantized weights released (compatible with major frameworks). API pricing ~$0.06 input / $0.36 output per million tokens. Strong GGUF activity including uncensored variants.

### Hugging Face Transformers v5.26.0 (Dec 4)
- Native support for Qwen4 / Qwen4 MoE, Ai2 Molmo 3, WeatherNext 2, Liquid Codec. No trust_remote_code needed for these. Breaking refactors to RotaryEmbedding and Indexers; kernels to mamba-ssm v6 and flash-attn4 v2.

## New / Stabilizing Infrastructure (Dec 4-6)

### Multiverse Computing Ash (Dec 4, 2026)
- **Type:** Compact vision-language-action (VLA) models derived from Physical Intelligence π0.5 via CompactifAI compression. Ash-Droid (1.51B generalist) and Ash-Libero (1.46B specialist). ~60% smaller than 3.62B original.
- **Role:** Edge robotics / physical AI. Offline on 8GB Jetson Orin Nano Super (~230ms/decision, ~4 decisions/sec, ~2.9GB peak). Reported higher task success than original on MolmoSpaces (+~10 pts), RoboLab, LIBERO-PRO (simulation). First public CompactifAI application to robotics.
- **Status:** Weights on HF (gated, access conditions). Revenue-capped license (free below ~$20M annual revenue). Input/output compatible with π0.5 variants.

### NASA BridgeRNA (early Dec 2026, on HF)
- **Type:** Open-source ~45.6M parameter foundation model for gene expression (Transformer, 12 layers). Trained on NASA spaceflight + NIH/public human/mouse data.
- **Role:** Biological research: astronaut health (spaceflight effects), cancer survival prediction, drug sensitivity, gene association, missing data imputation. Near-0.90 correlation with 70% data masked; outperforms some larger models in tests.
- **Status:** Weights, config, gene tables on HF (nasa-compbio/NASA-BridgeRNA-Foundation-Model). Code on GitHub. Visualization portal. Open for community research.

### Ai2 Molmo 3 (Dec 3-4, 2026)
- **Type:** Open vision-language model family (4B + 8B). Adds 3D perception, depth estimation, surface normals, multi-view point matching, native segmentation, and 3D grounding (points, segmentation masks, or 3D bounding boxes with confidence scores).
- **Role:** Spatial understanding, embodied reasoning, and robotics. 4B reported at 98.2% on LIBERO as a robotic policy backbone. Strong Depth-Eval and spatial/embodied QA results versus several closed models. Built on SigLIP 2 vision encoder + Qwen3-initialized decoder with 2D-to-3D augmentation.
- **Status:** Weights, 11 new training datasets, and code released. Native support in Hugging Face Transformers 5.26.0 (standard auto classes, no `trust_remote_code`). Final major release in Ai2 Beyond the Model series. Full openness emphasized.

## New / Stabilizing Infrastructure (Dec 1-3)

### Google MedGemma 2 (Dec 3, 2026)
- **Type:** Open healthcare model family built on Gemma 4. Variants include 26B MoE (`medgemma-2-26B-A4B-it`) for hospital-scale servers and E4B for edge/mobile/offline workstations.
- **Role:** Clinical reasoning and toolchain workflows. Native tool calling for patient-record retrieval, clinical calculations, and medical-source citations. Supports text + medical imaging (audio on smaller variant).
- **Status:** Open weights released. Positioned for healthcare developer use cases.

### Salesforce SOV-Omni-1-Mini (recent)
- **Type:** Open-weight 31B speech understanding and reasoning model (continuous speech encoder paired with Gemma 4 31B backbone). Apache 2.0. Handles long audio context natively without cascade.
- **Role:** Voice agents that act on spoken requests. Strong reported results among open models on voice and audio benchmarks.
- **Status:** Weights on Hugging Face.

### Tether AI Research VisionPsy2 (recent)
- **Type:** Sub-1B on-device vision-language models (VisionPsy2-850M and compressed 490M).
- **Role:** Edge multimodal understanding. Useful case study in evaluation discipline, post-training, pruning, and deployment constraints below 1B parameters. Strong average scores for size.
- **Status:** Released for on-device use.

### Amazon Ergo (Dec 1, 2026)
- **Type:** Open-weight MoE (1.1T total / 55B active), 1M context. Custom Amazon Ergo license (not standard OSS).
- **Role:** Software engineering and long-running agent work. Positioned as best US open model at coding. ~$1/M input tokens on Bedrock.
- **Status:** Weights on HF (MXFP4/MXFP8/BF16). First open-weight from Amazon Frontier Model Research team. Remains high on trending (#2).

*Note: Full historical entries remain below this refined top section. Older items are retained for continuity and marked as ongoing where still relevant. See git history for complete prior content.*
