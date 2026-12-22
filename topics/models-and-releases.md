# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-22

---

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

## New / Stabilizing Infrastructure (Dec 21)

### Hugging Face Trending Update (as of Dec 21)
- DeepSeek-V4.1-Flash-1214 remains #1.
- Mistral NemoChonk Nano and Flash previews continue strong rise.
- Muse Glimmer 1.5 and its GGUF packs climbing.
- LoyalAI loyal-6gb (ternary compression), Apple FLiTo (image-to-3D), NVIDIA Cascade-3, ACE-Music also notable.

[Prior sections from Dec 19-20 and earlier retained below for continuity.]

## New / Stabilizing Infrastructure (Dec 19-20)

### NVIDIA Nemotron-Labs Cascade-3-30B-A3B (Dec 18)
- **Type:** Open 30B MoE (~3B active) hybrid architecture (Mamba + MoE + attention). OpenMDW 1.1. 1M context.
- **Role:** Agentic coding specialist. Trained on nearly 1M environments (SWE, terminal, front-end, cyber, 3D) with Cascade RL + multi-domain on-policy distillation. Strong Terminal-Bench 2.1 (~85.3 near Qwen4), SWE Verified (~75.7), CyberGym. Single H100 feasible.
- **Status:** On HF (`nvidia/Nemotron-Labs-Cascade-3-30B-A3B`). vLLM/SGLang support paths.

### Prime Intellect INTELLECT-4 (Dec 18-19)
- **Type:** 284B MoE (13B active), 1M context, MIT. Native recursive language model post-trained from DeepSeek-V4-Flash-Base.
- **Role:** Long-horizon agentic work (persistent Python kernel, tools from code, sub-agents, context compaction). Full open stack (prime-rl, verifiers, Prime Agent). Vendor benchmarks beat same-base DeepSeek on many agentic suites.
- **Status:** On HF, OpenRouter (~$0.10/$0.40), free in Prime Agent. vLLM support.

### Hugging Face SmolSwarm-9B (Dec 17-19)
- **Type:** 9B self-distilled from Qwen3.5-9B (Apache 2.0) for multi-agent collaboration via shared message board (no orchestrator).
- **Role:** Trained collaboration: 4 agents ~76% on AoPS Bench (matching or beating 16 untrained base agents at ~5x fewer tokens). Transfers to held-out SmallMath.
- **Status:** Weights + FineSwarms-Math dataset + code on HF/GitHub (`HuggingFaceSwarms/SmolSwarm-9B`).

## New / Stabilizing Infrastructure (Dec 18-19)

### Meta Muse Glimmer 1.5 (Dec 18)
- **Type:** 30B dense open-weight multimodal model (Apache 2.0). Text/image/video input, text output. 1M-token context. Distilled from larger Muse Wonder.
- **Role:** Local agentic and coding work on consumer hardware (single 24GB GPU or 32GB Mac). Leads models under ~50B on AA Intelligence Index (~31). Large gains in agentic coding (DeepSWE ~74.1, Terminal-Bench ~35). Quantized INT4/NVFP4 (~22 GiB + 1M KV). Open muse-inference engine.
- **Status:** Available on Hugging Face (meta-models collection, e.g. Muse-Glimmer-1.5-30B) and dev.meta.ai. Day-0 support paths in major stacks. Strong local privacy use case.

### Google Gemini Helium (Dec 18)
- **Type:** Midrange general-purpose model (Gemini family). Multiple thinking levels.
- **Role:** High-volume coding and subagent workloads. Strong AutomationBench scores (52-55%). Lower output token usage than prior midrange. 1M context.
- **Status:** Released via Google Gemini API / AI Studio. Pricing ~$1.50/$7.50 per M.

### OpenAI GPT-Live-1.2 (Dec 18)
- **Type:** Full-duplex live video + audio model.
- **Role:** Simultaneous listen/speak/see with screen sharing. Improved noisy and multi-speaker understanding. Default for ChatGPT voice mode.
- **Status:** Live in ChatGPT and OpenAI API.

### Mistral 5 Nano & Flash (NemoChonk) (Dec 17, ongoing hot)
- **Type:** Open-weight MoE previews (Nano 95B total/~7B active; Flash 422B/~24B active). Partnership with NVIDIA / Nemotron Coalition. Mistral Ecosystem Open-Weight 5 license.
- **Role:** Efficient frontier agents. Nano runs on single H100, claims strong efficiency. Flash on par with DeepSeek V4.1 Flash on AA Index (~40), much cheaper/faster than larger Chinese models. 1M context.
- **Status:** Available on Hugging Face. API pricing competitive. Rising fast in HF trending.

### DeepSeek-V4.1-Flash-1214 (ongoing dominant)
- **Type:** Open multimodal MoE. MIT. ~552B total / 16B active, 1M context.
- **Role:** Still #1 HF trending. Strong coding/agent packaging wave (Unsloth GGUF, etc.). Low-cost API on Together AI.
- **Status:** Official + community quants. Day-0 local support. Jointly trained on Huawei + Nvidia.

[Prior entries from Dec 17-18 and earlier retained below for continuity. See git history for complete prior content.]

## New / Stabilizing Infrastructure (Dec 17-18)

### Mistral 5 Nano & Flash (NemoChonk) (Dec 17)
- **Type:** Open-weight MoE previews (Nano 95B total/~7B active; Flash 422B/~24B active). Partnership with NVIDIA / Nemotron Coalition. Mistral Ecosystem Open-Weight 5 license.
- **Role:** Efficient frontier agents. Nano runs on single H100, claims Claude Haiku 5.5 parity and strong cyber refusal. Flash on par with DeepSeek V4.1 Flash on AA Index (~40.4), much cheaper/faster than larger Chinese models (e.g. Kimi). 1M context, 256K max output.
- **Status:** Available on Hugging Face. API pricing competitive (Nano ~$0.105/$0.30 M in/out; Flash $0.21/$0.60). Aimed at European/open challenge to Chinese open dominance.

### Anthropic Claude Conjectures (Dec 17-18)
- **Type:** Public catalog of agent-generated scientific (biology) conjectures from public data.
- **Role:** ~270+ claims for independent verification. Up to $100M grants + Claude credits.
- **Status:** Released publicly. Academic/nonprofit applicants.

### Thinking Machines Inkling Interaction (Dec 17)
- **Type:** Real-time multimodal interaction model.
- **Role:** Listens/responds while following video/screen; can delegate tasks to other agents mid-conversation.
- **Status:** Public testing launched.

### Meta Muse Video 2 / Realtime Voice / Image 2 (Dec 17-18)
- **Type:** Video generation (with audio), speech-to-speech, image models.
- **Role:** Muse Video 2 tops multiple AA video leaderboards (30s+ with synced audio). Realtime Voice for fluent agent conversations. Available via Meta Model API.
- **Status:** Released to developers.

### NVIDIA Nemotron 3.5 Decision (ongoing, Dec 15+)
- **Type:** Open 8.49B decision model (probabilities over options, not text generation). OpenMDW 1.1.
- **Role:** Fast structured agent choices (routing, tool select, safety). Scores 66 on AA Decision Index (tied #1 open <10B). ~98ms latency.
- **Status:** On HF (BF16/NVFP4), multiple providers, vLLM/SGLang/llama.cpp.

### Sabi-Noema-1.5 (ongoing, Dec 16+)
- **Type:** 27B (Qwen3.8 base) with LoopRes (middle layers twice → 96 effective). Apache 2.0, 262K context.
- **Role:** Extra depth for agentic/coding without extra weights. Strong Terminal-Bench claims; Q4 fits 16GB single card.
- **Status:** Open on HF. Local-friendly.

### DeepSeek-V4.1-Flash-1214 (ongoing dominant)
- **Type:** Open multimodal MoE. MIT. ~763B, 1M context.
- **Role:** Still #1 HF trending. Strong coding/agent packaging wave (Unsloth GGUF, etc.).
- **Status:** Official + community quants. Day-0 local support.

[Prior entries from Dec 16-17 and earlier retained below for continuity. See git history for complete prior content.]
