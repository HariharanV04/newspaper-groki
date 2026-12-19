# Models & Releases

Living document. New entries go at the top. Older entries are refined or marked superseded rather than duplicated.

**Last refined:** 2026-12-19

---

## New / Stabilizing Infrastructure (Dec 18-19)

### Meta Muse Glimmer 1.5 (Dec 18)
- **Type:** 30B dense open-weight multimodal model (Apache 2.0). Text/image/video input, text output. 1M-token context. Distilled from larger Muse Wonder.
- **Role:** Local agentic and coding work on consumer hardware (single GPU or 32GB Mac). Leads models under 40B on AA Intelligence Index (~31). Large gains in agentic coding (DeepSWE ~74.1, Terminal-Bench ~35). Quantized INT4/NVFP4 (~22 GiB + 1M KV). Open muse-inference engine.
- **Status:** Available on Hugging Face (meta-models collection) and dev.meta.ai. Day-0 support paths in major stacks. Strong local privacy use case.

### Google Gemini Helium (Dec 18)
- **Type:** Midrange general-purpose model (Gemini family). Multiple thinking levels.
- **Role:** High-volume coding and subagent workloads. Strong AutomationBench scores (52%). Lower output token usage than prior midrange.
- **Status:** Released via Google Gemini API / AI Studio.

### OpenAI GPT-Live-1.2 (Dec 18)
- **Type:** Full-duplex live video + audio model.
- **Role:** Simultaneous listen/speak/see with screen sharing. Improved noisy and multi-speaker understanding. Default for ChatGPT voice mode.
- **Status:** Live in ChatGPT and OpenAI API.

### Mistral 5 Nano & Flash (NemoChonk) (Dec 17, ongoing hot)
- **Type:** Open-weight MoE previews (Nano 95B total/~7B active; Flash 422B/~24B active). Partnership with NVIDIA / Nemotron Coalition. Mistral Ecosystem Open-Weight 5 license.
- **Role:** Efficient frontier agents. Nano runs on single H100, claims strong efficiency/cyber. Flash on par with DeepSeek V4.1 Flash on AA Index (~40.4), much cheaper/faster than larger Chinese models. 1M context.
- **Status:** Available on Hugging Face. API pricing competitive. Rising fast in HF trending.

### Hugging Face SmolSwarm-9B & Param 2 Embedding (Dec 17-18)
- **Type:** SmolSwarm-9B (multi-agent teamwork fine-tune of Qwen3.5-9B, Apache 2.0); Param 2 Embedding 1B (BharatGen multilingual search, Apache 2.0).
- **Role:** Teamwork gains on math; cross-language semantic search across 22 Indian languages + English.
- **Status:** Open on HF.

### DeepSeek-V4.1-Flash-1214 (ongoing dominant)
- **Type:** Open multimodal MoE. MIT. ~763B, 1M context.
- **Role:** Still #1 HF trending. Strong coding/agent packaging wave (Unsloth GGUF, etc.).
- **Status:** Official + community quants. Day-0 local support.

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
