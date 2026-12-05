# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-05

---

## New / Stabilizing Infrastructure (Dec 3-5)

### Ai2 Molmo 3 (Dec 3-4, 2026)
- **Type:** Open vision-language model family (4B + 8B). Adds 3D perception, depth estimation, surface normals, multi-view point matching, native segmentation, and 3D grounding (points, segmentation masks, or 3D bounding boxes with confidence scores).
- **Role:** Spatial understanding, embodied reasoning, and robotics. 4B reported at 98.2% on LIBERO as a robotic policy backbone. Strong Depth-Eval and spatial/embodied QA results versus several closed models. Built on SigLIP 2 vision encoder + Qwen3-initialized decoder with 2D-to-3D augmentation.
- **Status:** Weights, 11 new training datasets, and code released (code noted as forthcoming in some reports). Native support in Hugging Face Transformers 5.26.0 (standard auto classes, no `trust_remote_code`). Final major release in Ai2 Beyond the Model series. Full openness emphasized.

### Qwen4-35B-A3B (Alibaba / Qwen, Dec 3-4, 2026)
- **Type:** First open-weight model in the Qwen4 series. Native multimodal Mixture-of-Experts (35B total / ~3B active parameters per token), 1,048,576-token context. Supports text, image, and video inputs. Apache 2.0.
- **Role:** Efficient high-capability multimodal reasoning and long-context work. Designed for deployment trade-offs around memory, latency, and capability. Early community feedback strong; GGUF variants appearing rapidly.
- **Status:** Weights on Hugging Face. Day-1 support in Transformers (architecture merge), llama.cpp, Ollama, and vLLM. API pricing listed at approximately $0.06 input / $0.36 output per million tokens (with cheaper cached reads). Currently leading HF trending.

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

## New / Stabilizing Infrastructure (Dec 1-2)

### Ai2 DR Tulu 2 (Dec 1, 2026)
- **Type:** Fully open deep research agent. DR-Tulu2-4B (4B params, no distillation, RL from Qwen3.5-4B). 128k context, up to 150 tool calls.
- **Role:** SOTA among open DR agents on 9/10 benchmarks. +9.7 pts avg over Tongyi DeepResearch (+ summarizer) across web/finance/science. Beats larger Nemotron-based agent by >8 pts. Trained in simulated environments (DR-Anything: local docs + BM25) with no sim-to-real gap. Costs ~$17 vs thousands on live APIs.
- **Status:** Weights, code, simulated environments, tech report fully released (HF/GitHub). Second of Ai2 Beyond the Model series. Full reproducibility for researchers.

### Amazon Ergo (Dec 1, 2026)
- **Type:** Open-weight MoE (1.1T total / 55B active), 1M context. Custom Amazon Ergo license (not standard OSS).
- **Role:** Software engineering and long-running agent work. Positioned as best US open model at coding. ~$1/M input tokens on Bedrock.
- **Status:** Weights on HF (MXFP4/MXFP8/BF16). First open-weight from Amazon Frontier Model Research team. Remains high on trending.

### Google DeepMind CellGemma (Dec 1, 2026)
- **Type:** Open foundation model for cellular biology.
- **Role:** Predicts human cell responses to drugs, immune signals, genetic perturbations. Enables in-silico screening; applications in oncology (e.g., resistant tumors + CAR-T).
- **Status:** Open weights released.

### NVIDIA Nemotron 4 family (Dec 1, 2026)
- **Type:** Open models. Nemotron 4 Super (efficient agentic, 5x faster tokens, early 2027). Domain models for finance, self-driving, healthcare. GR00T 2 (robotics world action on Cosmos). Alpamayo 2 Edge (physical AI). CodonFM 5B available now.
- **Role:** Enterprise agents, robotics, physical AI, specialized domains. Highest efficiency in class claims for Super.
- **Status:** Announced; some available on HF/OpenRouter now; others staged.

### Mistral Clipstral (Dec 1, 2026)
- **Type:** Open-weights multimodal embedding model.
- **Status:** Released.

### Other Dec 1
- GLM-5.4 API live (Z.ai Loop Transformer).
- HF Transformers Jinja2Shell patch (v5.22.2).

## New / Stabilizing Infrastructure (Nov 30 - Dec 1)

### Ai2 Olmicro (Nov 30, 2026)
- **Type:** Fully open Apache 2.0 hybrid base language models (five sizes: 275M, 450M, 810M, 1.4B, 2.7B). 80% recurrent Gated DeltaNet layers + 20% full attention; no positional encodings; 64K context.
- **Role:** Accessible testbed for modern language model research at modest compute. 2.7B matches SmolLM3 3B on OlmoBaseEval (56.5 vs 56.7) with less than half the training tokens (5.27T vs 11.2T). Strong post-training potential (RL doubles MATH-500 at small sizes).
- **Status:** Weights, training data, code, evaluation results, and 1,707 intermediate checkpoints (with optimizer state) on HF (allenai/olmicro-*) and GitHub. First of Ai2's "Beyond the Model" series. Designed for transparency and reproducibility.

### Hugging Face Fall 2026 State of Open Source (Nov 30)
- Open models trail proprietary frontier by only a few months at roughly one-tenth the cost.
- Qwen3.8-27B: fastest likes ever (13k+ first month, 18k+ in three). Majority of most-liked open models from Chinese labs (Qwen, Kimi, DeepSeek).
- Coding/agents close (GLM-5.3/Kimi K3 ~69% DeepSWE vs Fable 5 70% at much lower cost). Science lags (Intelligence Index ~32 vs Claude Opus 5.5 58).
- Hub >3M models; agent activity high. Western open strong (Inkling-2-Mini fastest Western debut). Nemotron 3.5 Lightning leads downloads.

### HF Official Benchmarks snapshot (Nov 30)
- 65 official benchmarks, 1,589 entries. New finance_agent #1: deepseek-ai/DeepSeek-V4.1-Flash.
- Top orgs by #1 spots: FINAL-Bench (11), moonshotai (6), zai-org (6).
- Examples: Intern-S2-Preview-397B (MMLU-Pro), Darwin-180B-RSI (GPQA), Kimi-K3.1-Pro (HLE), Ornith-1.5-397B (SWE-Verified), Inkling-2-Small (SWE-Pro), Qwen3.8-2.4T-A95B, Seshat-agent-pro, OCRia-1.
- Self-reported; evaluation settings differ. Useful for tracking relative movement.

### Inkling ecosystem & local variants (ongoing)
- thinkingmachines/Inkling-2-Mini still high on trending. Ternary-Bonsai-2.5-27B-GGUF remains high on trending (local ~6GB agent model). Heavy GGUF/quant/abliterated activity.

*Note: Full historical entries remain below this refined top section. Older items are retained for continuity and marked as ongoing where still relevant. See git history for complete prior content.*
