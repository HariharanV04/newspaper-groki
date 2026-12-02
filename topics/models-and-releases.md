# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-02

---

## New / Stabilizing Infrastructure (Dec 1-2)

### Ai2 DR Tulu 2 (Dec 1, 2026)
- **Type:** Fully open deep research agent. DR-Tulu2-4B (4B params, no distillation, RL from Qwen3.5-4B). 128k context, up to 150 tool calls.
- **Role:** SOTA among open DR agents on 9/10 benchmarks. +9.7 pts avg over Tongyi DeepResearch (+ summarizer) across web/finance/science. Beats larger Nemotron-based agent by >8 pts. Trained in simulated environments (DR-Anything: local docs + BM25) with no sim-to-real gap. Costs ~$17 vs thousands on live APIs.
- **Status:** Weights, code, simulated environments, tech report fully released (HF/GitHub). Second of Ai2 Beyond the Model series. Full reproducibility for researchers.

### Amazon Ergo (Dec 1, 2026)
- **Type:** Open-weight MoE (1.1T total / 55B active), 1M context. Custom Amazon Ergo license (not standard OSS).
- **Role:** Software engineering and long-running agent work. Positioned as best US open model at coding. ~$1/M input tokens on Bedrock.
- **Status:** Weights on HF (MXFP4/MXFP8/BF16). First open-weight from Amazon Frontier Model Research team.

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
- thinkingmachines/Inkling-2-Mini still #1 trending. Ternary-Bonsai-2.5-27B-GGUF remains high on trending (local ~6GB agent model). Heavy GGUF/quant/abliterated activity.

## New / Stabilizing Infrastructure (Nov 29-30)

### StepFun HungerG / Step 5 (claimed Nov 30, 2026)
- **Type:** Stealth/early test version of Step 5 flagship (same sparse MoE architecture as Step 5 Preview: ~600B total / ~27B active, 1M context, multimodal in → text). Open weights for Preview previously released (FP8/BF16 on HF).
- **Role:** Strong coding/agent performance; HungerG was free/testable on Qoder and OpenCode, ranked high in weekly calls, noted for speed, efficiency, and tool-use loops without heavy monologues.
- **Status:** Officially claimed by StepFun on Nov 30 ("HungerG, step into the light. Step 5 is coming."). Preview open; full Step 5 imminent. Strong developer feedback. Check HF/StepFun for latest weights/API.

### Inkling ecosystem & local variants (ongoing, new Nov 29)
- thinkingmachines/Inkling-2-Mini still #1 trending. New: ccore/Inkling-2-Mini-3D-Coder (interactive Three.js generation, token-efficient), webbrain-one/WebBrain-RingLoop-16B-A1.4B (looped on Ring-mini-2.0), moeru-ai/Verre-26B-A3B-Preview (post-trained on Inkling), quant/abliterated GGUFs, EXL3 builds fitting under 16GB.
- Ternary-Bonsai-2.5-27B-GGUF remains high on trending (local ~6GB agent model).

## New / Stabilizing Infrastructure (Nov 24-25)

### Z.ai / Zhipu GLM-5.4 (Nov 23-24, 2026)
- **Type:** Closed (hosted) Loop Transformer flagship. ~750B scale; 28 shared layers of GLM-5 base run twice. 1M context, native multimodal.
- **Role:** Generalized Coding — deeper reasoning for code that produces video, games, 3D models, mechanical designs, etc. Claims 2T-3T-class intelligence with controlled compute overhead.
- **Status:** Live in GLM Coding Plan, ZCode, Z.ai Chat. API and open weights planned after safety work. Improved vulnerability detection vs prior version. Speeds up to ~200 tok/s off-peak. Watch for marathon-thinking edge cases.

### Baidu ERNIE 5.5 Flash Preview (Nov 23-24, 2026)
- **Type:** Open Apache 2.0 MoE (280B total / 14B active), 1M context, tool calling. Post-trained checkpoint (base has geo restrictions).
- **Role:** Efficient high-capability multimodal/reasoning with thinking modes.
- **Status:** Weights on HF/ModelScope (FP8/FP4/BF16 + draft head). Day-0 vLLM plugin support. Unfinished checkpoint per vendor.

### PrismML Ternary Bonsai 2.5 27B (Nov 24, 2026)
- **Type:** Open weights GGUF ternary-quantized (~5.9GB). Built on Qwen3.8-27B.
- **Role:** Long-horizon agent runs with reduced overthinking/tokens. SWE-bench Verified gains reported.
- **Status:** Available for llama.cpp (NVIDIA/Intel) and MLX (Mac). Local-friendly. Still high on HF trending.

### Ant Group Ling-3.2-air (Nov 23-24, 2026)
- **Type:** Open MIT multimodal MoE (124B total / 5.5B active), 1M context.
- **Role:** Document reasoning, back-office workflows, multimodal agents.
- **Status:** Weights on HF. Strong reported agentic gains.

### Tencent Hy-MT3 (Nov 24, 2026)
- **Type:** Open Apache 2.0 translation family (1.8B/7B/30B-A3B). 102 languages.
- **Role:** High-quality game/localization/image-text translation with fewer errors.
- **Status:** Weights + quantized on HF/ModelScope. vLLM/SGLang recipes. TransRubric grader open-sourced.

### SenseTime SenseNova U1.6 (Nov 24, 2026)
- **Type:** Open Apache 2.0 8B unified image model with self-correction.
- **Role:** Understand/generate/edit images; auto-fixes blur, typos, numbering.
- **Status:** Weights + LoRAs/FP8/GGUF/ComfyUI on HF.

### Other recent (Nov 24)
- NVIDIA Nemotron-Labs-Image-30B-A3B: Open visual model on HF. Still trending.
- Sand AI MAGI-2: 480B video gen (1080p + audio); open weights soon.
- Cognition SWE-2.1: RL-trained coding model (free on Devin tiers).

## New / Stabilizing Infrastructure (Nov 23-24)

### Ant Group LingSante medical models (Nov 23, 2026)
- **Type:** Open MIT. LingSante-3.1-flash (560B/25B active hybrid-linear MoE, 1M context) and LingSante-3.1-air-VL (124B/5.5B active multimodal).
- **Role:** Clinical reasoning, tool-calling, medical imaging/reports, health assessments. From Afu app (large user base).
- **Status:** Initial weights on HF for research/local deployment.

### China Telecom Xing4.1-Preview (Nov 22, 2026)
- **Type:** Open Apache 2.0 MoE (285B total / ~17B active), MLA + sparse attention, native 1M context.
- **Role:** Agentic coding and long-horizon agents.
- **Status:** BF16 weights on HF + API on Tianyi platform.

### Other recent (Nov 22-23)
- MemTensor MemT-1.0-Pro: Memory-native model (554B/59B on Nemotron base), open weights.
- OCRia-nano-1 (LlamaIndex): Tiny 8.1M CPU document models (modified Open RAIL). Still relevant on trending.
- Clover-35B-A3B-Preview: Diffusion LM (35B/3B), claimed strong SWE scores.
- Upstage Solar Mini 4.5 Preview: 35B/3B MoE, 512K context.

## New / Stabilizing Infrastructure (Nov 20-21)

### Thinking Machines Inkling 2 Mini (Nov 20, 2026)
- **Type:** Open Apache 2.0 looped MoE multimodal (~26.4B total / 3.4B active; research varloop option). Text+image in, text out, 1M context. ~20GB checkpoint.
- **Role:** High-capability local/edge model for agents, coding, chat, RAG. Leads open models <100B on several agent benches. Still #1 trending on HF.
- **Status:** Weights on HF. Supports Transformers, llama.cpp, MLX, SGLang, Ollama. Available on Tinker. Designed for 32GB+ unified memory devices. Heavy GGUF activity. New derivatives and sub-16GB quant routes emerging.

### Tencent Hy4 full open weights (Nov 20, 2026)
- **Type:** Natively multimodal MoE flagship (770B total / 49B active + vision). 1M context, vision + computer use.
- **Role:** Long-horizon multimodal agentic work, coding, office, research. Now self-hostable.
- **Status:** Hy4, Hy4-FP8, base on HF/ModelScope/GitCode under Tencent Hy License 1.0 (commercial restrictions for large MaaS). Day-0 vLLM/SGLang. System Card with safety evals (cyber/bio). GGUF available. Hy4-flash continues trending.

### Tencent WeMM-Video family (Nov 20, 2026)
- **Type:** Omni-modal (text/image/audio/video → text). 2B/4B/9B dense + 35B-A3B MoE.
- **Role:** Joint audio-visual video understanding. Claimed open SOTA.
- **Status:** Apache 2.0 weights + quantized builds on HF. Technical report released.

### Cloudflare Clairic (Nov 20, 2026)
- **Type:** Open Apache 2.0 27B (on Qwen3.8-27B) + 9B flash for structured schema extraction from text/JSON/images.
- **Role:** High-accuracy structured data extraction, faster than OCR pipelines.
- **Status:** Weights on HF. Flash low-latency.

### NVIDIA Nemotron-Labs-Sigma (Nov 21, 2026)
- **Type:** 14 open continuous diffusion language model checkpoints.
- **Status:** Open weights released.

## Ongoing / Recent (Nov 17-19)

### Google Gemini 4 Neon (Nov 18, 2026)
- **Type:** Closed mid-tier Gemini 4 model (adapted from Carbon). Multimodal (text/image/video/audio/PDF), 1M context, thinking levels low/medium/high/xhigh.
- **Role:** Frontier-level intelligence for complex coding, knowledge work, and science at higher speed and lower cost than top-end models.
- **Status:** API $3/$15 per M tokens (cached $0.15). Live in Gemini API/AI Studio, Antigravity (Pro/Ultra), Gemini app (replaces Argon), GitHub Copilot. Strong AA Index (~61 xhigh), #1 Coding Agent Index, Vals, Terminal-Bench, science benches. No free tier. Knowledge cutoff ~March 2026.

### RadixArk DaisyRose-27B (Nov 18, 2026)
- **Type:** Open Apache 2.0 RL-tuned Qwen3.8-27B (BF16/FP8/NVFP4). 256K context, image input retained.
- **Role:** Efficient post-training for long-horizon agent tasks; large gains from small curated data + compute.
- **Status:** Weights on HF. Terminal-Bench 4.1 5.6% → 12.0%; gains on SWE-bench Pro, DeepSWE, IFBench, GPQA etc. Trained 18 days / 144 H200s on 1,200 tasks.

### Reson8 Rumble-2-Flash (Nov 18, 2026)
- **Type:** Open Apache 2.0 0.5B speech ASR, 40+ languages, auto detection.
- **Role:** High-efficiency multilingual ASR matching larger models on real call-center and Open ASR benches; very high throughput.
- **Status:** Weights on HF. Native Transformers/vLLM support. Practical for edge/deploy.

### OVHcloud Olala mini 7A1B (Nov 19, 2026)
- **Type:** Open Apache 2.0 hybrid Mamba-3/attention MoE (~6.8B / ~1B active), 32K context.
- **Role:** Compact reasoning model from European cloud provider.
- **Status:** Weights on HF (base/SFT/GGUF/MLX).

### Microsoft Aion 1.0 Instruct (Nov 18, 2026)
- **Type:** Open MIT 2.3B (32K, 8 languages).
- **Role:** Small language model; optimized version for Windows OS by early 2027.
- **Status:** Weights on HF.

### Phancy Phai-A1 (Nov 18, 2026)
- **Type:** Open (Apache) fast coding/agent model post-trained from Qwen, 1M context.
- **Role:** PC/Huawei Ascend runnable agentic coding.
- **Status:** Open weights released.

### Tencent Hy4 flash (open weights Nov 17-18, 2026)
- **Type:** Open multimodal MoE (220-224B total / 12B active, incl. Engram), 1M context.
- **Role:** Cost-efficient multimodal and long-context work; now self-hostable.
- **Status:** Weights (base/FP8) on HF/ModelScope under Tencent Hy License. Strongly trending. Prior ultra-cheap API ($0.07/$0.281).

*Note: Full historical entries remain below this refined top section. Older items are retained for continuity and marked as ongoing where still relevant. See git history for complete prior content.*
