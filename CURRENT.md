# Current AI Briefing

**Last updated:** 2026-12-05

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24-48h (Dec 3 - Dec 5)
- **Ai2 Molmo 3 (Dec 3-4)**: Open vision-language model family (4B + 8B). Adds 3D perception, depth estimation, surface normals, multi-view point matching, native segmentation, and 3D grounding (points / masks / 3D bounding boxes with confidence). Built on SigLIP 2 + Qwen3-initialized decoder with 2D-to-3D augmentation. 4B hits 98.2% on LIBERO as robotic policy backbone. Strong on Depth-Eval (~83) and spatial/embodied QA vs several closed models. Weights, 11 new training datasets, and code released (code noted as coming soon in some reports). Native support in Hugging Face Transformers 5.26.0 (no `trust_remote_code`). Part of Ai2 Beyond the Model series (final major release of the week).
- **Qwen4-35B-A3B (Alibaba / Qwen, Dec 3-4)**: First open-weight model in the Qwen4 series. Native multimodal MoE (35B total / ~3B active parameters), 1,048,576-token context. Supports text, image, and video. Apache 2.0. Day-1 support in Transformers (architecture merge), llama.cpp, Ollama, vLLM. API pricing listed at $0.06 input / $0.36 output per million tokens (cached lower). Strong early community uptake and GGUF variants.
- **Google MedGemma 2 (Dec 3)**: Open healthcare model family built on Gemma 4. Variants include 26B MoE (`medgemma-2-26B-A4B-it`) for hospital-scale and E4B for edge/mobile. Native tool calling for patient-record retrieval, clinical calculations, and citations. Supports text + medical imaging (+ audio on smaller variant).
- **Salesforce SOV-Omni-1-Mini (recent)**: Open-weight 31B speech understanding and reasoning model (speech encoder + Gemma 4 31B backbone), Apache 2.0. Strong reported results on voice agent and audio benchmarks among open models. Handles long audio context natively.
- **Tether AI Research VisionPsy2 (recent)**: Sub-1B on-device vision-language models (VisionPsy2-850M and compressed 490M). Strong average scores across multimodal benchmarks for their size; useful case study in edge post-training and pruning.
- **Other notes**: GLM-5.4 (max) scored 42 on Artificial Analysis Intelligence Index v5.0.2 (up from prior). MiniMax M4 large MoE (2.74T total / 66B active, 1M context) announced. Fujitsu PHOTON hierarchical inference architecture + 35B sovereign model. HF Transformers received native Molmo 3 and Qwen4 support.

### Hugging Face trending (as of Dec 4-5, 2026)
1. **Qwen/Qwen4-35B-A3B** (image-text-to-text) — clear #1 with high trending score
2. Amazon-FMR/Ergo (text-generation)
3. baidu/Unlimited-SVG (image-text-to-text)
4. unsloth/Qwen4-35B-A3B-GGUF
5. thinkingmachines/Inkling-2-Mini
(Other notables: prism-ml/Ternary-Bonsai-2.5-27B-GGUF, kandinskylab/Kandinsky-ImageSR-2.0, ibm-granite/granite-docling-v2-2b, Lightricks/LTX-2.5, google/cellgemma-e4b.)

HF continues to show rapid open-weight uptake; Chinese labs remain dominant in likes/trending for many categories. Day-0 inference support remains excellent.

## Hugging Face & Ecosystem Updates
- Native Transformers support for Molmo 3 (v5.26.0) and Qwen4 architecture.
- Ai2 Beyond the Model series concluded major releases with Molmo 3 (following Olmicro, DR Tulu 2, etc.), emphasizing open weights + data + code + benchmarks.
- Strong early GGUF/quantized activity around Qwen4-35B-A3B.
- Trending emphasizes efficient multimodal MoEs, local/quantized models, and specialized open research models (3D VLM, medical, speech).

## Research (recent arXiv / HF Papers ~Dec 3-5 focus)
- **Molmo 3**: Open 3D-aware VLM with depth, normals, segmentation, and grounding. Reported strong results on spatial and robotic benchmarks. Tech details and datasets released alongside weights.
- Ongoing agent work: papers on agent harnesses, context management, simulated environments (DR Tulu 2 lineage), multi-agent communication, reward hacking, and physical reasoning.
- Diffusion / video world models, medical multimodal scaling, and efficiency techniques (caching, sparse attention) remain active.
- Broader themes: 3D spatial understanding in open VLMs, multimodal MoE efficiency with long context, medical foundation models with tool use, and continued focus on fully open research releases.

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Dec 4-5 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments and fine-tuning. Phone verification. No card.
- Google Colab free: T4 when available; session/quota limits (not guaranteed, up to ~12h).
- Hugging Face ZeroGPU: Shared NVIDIA RTX Pro 6000 Blackwell (half ~48GB / full ~96GB slices). Free accounts ~5 minutes/day for Gradio Spaces demos; PRO increases quota. Free accounts can host limited ZeroGPU Spaces.
- Modal: $30 free compute credits/month on Starter (serverless GPU).
- Lightning AI: Free studios + credits (reports of up to ~50 GPU hours + free Studio; restarts apply).
- Others: Cloudflare Workers AI (10k neurons/day), Groq free tier, Google AI Studio (Gemini free tiers), OpenRouter free models, NVIDIA NIM free endpoints, ModelScope free quotas, Paperspace limited free.
- Startup/student/research programs: Various credit grants (Inference.net, NVIDIA Inception, Vast.ai match, GREENAIBOX, etc.).
- Local stacks: llama.cpp, Ollama, vLLM, SGLang, MLX, Unsloth GGUFs. Excellent day-0 support for Qwen4-35B-A3B, Molmo 3, and other new open models. Strong for consumer hardware and edge.

**Hosting & tools:**
- Open weights gaining rapidly: Molmo 3, Qwen4-35B-A3B, MedGemma 2, SOV-Omni-1-Mini, VisionPsy2.
- Inference: Strong Transformers / vLLM / llama.cpp / Ollama support for new releases. Unsloth for local fine-tuning and GGUFs.
- HF Spaces / Gradio + ZeroGPU for free high-end inference demos.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Cline, OpenCode, and multi-agent frameworks continue to advance.

## Trending Themes
- Open 3D-aware vision-language models (Molmo 3) enabling better spatial reasoning, robotics, and embodied AI with full openness.
- Efficient multimodal MoEs with million-token context (Qwen4-35B-A3B) bringing strong capability closer to local and low-cost deployment.
- Medical and domain-specific open models (MedGemma 2) with native tool use.
- Continued dominance of Chinese labs in HF likes and trending, with rapid open-weight releases.
- Full openness in research models (weights + data + code + benchmarks) as a differentiator (Ai2 series).
- Free/low-cost compute remains stable (Kaggle primary for training; ZeroGPU for demos); local inference stacks critical for cost and privacy.
- Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
