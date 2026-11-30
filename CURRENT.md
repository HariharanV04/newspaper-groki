# Current AI Briefing

**Last updated:** 2026-11-30

This file is always overwritten with the latest full snapshot. For history and refined topic tracking, see `topics/` and `archive/`.

---

## Major Frontier & Open Model Releases (Past 24h focus)

### New / notable in past ~24h (Nov 29-30)
- **StepFun HungerG claimed as early Step 5**: On Nov 30, StepFun officially claimed the anonymous/stealth model HungerG (which had been free/testable on Qoder and OpenCode, ranking high in weekly calls) as an early test version of its next-generation flagship Step 5. Same architecture as Step 5 Preview (600B total / ~27B active MoE, 1M context, multimodal in → text out, open weights previously released). HungerG described as smarter/more efficient; Step 5 imminent. Strong developer feedback on coding/agent speed and tool use.
- **HF Official Benchmarks Daily (2026-11-30)**: 65 official benchmarks, 1,589 leaderboard entries. New #1 on finance_agent: deepseek-ai/DeepSeek-V4.1-Flash (65.428). Leading orgs by #1 spots: FINAL-Bench (11), moonshotai (6), zai-org (6), Qwen (3), deepseek-ai (3). Notable #1s include Intern-S2-Preview-397B (MMLU-Pro 89.75), Darwin-180B-RSI (GPQA 94.44), Kimi-K3.1-Pro (HLE 70), Ornith-1.5-397B (SWE-bench_Verified 86), Inkling-2-Small (SWE-bench_Pro 97.7), Qwen3.8-2.4T-A95B (WildClawBench), Seshat-agent-pro (terminal-bench), OCRia-1 (ParseBench), etc. Most entries self-reported; settings vary.
- **Inkling-2-Mini still #1 trending on HF** (and Unsloth GGUF high downloads). New variants: ccore/Inkling-2-Mini-3D-Coder (Nov 29, generates interactive Three.js with fewer tokens), webbrain-one/WebBrain-RingLoop-16B-A1.4B (looped on Ring-mini), moeru-ai/Verre-26B-A3B-Preview (post-trained on Inkling), various quant/abliterated GGUFs, Kandinsky-ImageSR prune. Ternary-Bonsai-2.5-27B-GGUF remains top-tier (high downloads, local agent-friendly ~6GB).
- Ongoing strength: Baidu ERNIE-5.5-Flash-Preview (Apache, 280B/14B, 1M), inclusionAI Ling-3.2-air (MIT), NVIDIA Nemotron-Labs-Image-30B-A3B (autoregressive image), Sber GigaChat 4 (708B MIT MoE), LTX-2.5 video, OCRia-nano-1 (tiny CPU OCR), Sulphur-3, voice-isolator.
- Anthropic: claude-sonnet-4.5 removed from /v1/models list on retirement date (Nov 30).
- Other: Various Inkling derivatives, Ming-Image, DepthPro2, etc. climbing or holding.

### Hugging Face trending (as of Nov 30 ~04:45 UTC)
1. thinkingmachines/Inkling-2-Mini (image-text-to-text, ~6.8K likes, high downloads)
2. prism-ml/Ternary-Bonsai-2.5-27B-GGUF (text-generation, rising hard)
3. unsloth/Inkling-2-Mini-GGUF (millions of downloads)
4. SulphurAI/Sulphur-3
5. Lightricks/LTX-2.5 (image-to-video)
6. kandinskylab/Kandinsky-ImageSR-2.0
7. ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF
8. llamaindex/OCRia-nano-1
9. AtomicChat/Inkling-2-Mini-Uncensored-GGUF
10. nvidia/Nemotron-Labs-Image-30B-A3B
(Plus Ling-3.2-air, ERNIE-5.5-Flash-Preview, Qwen3.8-27B, etc.)

Strong continued activity on efficient local/quantized models (Inkling variants + ternary Bonsai), image/video generation, and specialized open models.

## Hugging Face & Ecosystem Updates
- Daily official benchmarks update (QuantID) highlights shifts (DeepSeek on finance_agent) and leadership by FINAL-Bench, Moonshot, Z.ai/Qwen orgs.
- Day-0/strong support continues for new open models across Transformers, vLLM, SGLang, Unsloth, llama.cpp, MLX.
- Local/edge accessibility accelerating with ternary/quantized efficient models and GGUF dominance. Inkling Mini and Ternary Bonsai practical on consumer hardware / single high-end GPUs. New EXL3 builds fitting Inkling Mini under 16GB.
- HF Blog recent themes: efficiency, document pipelines, local inference benchmarks (AMD), multi-agent, video on Trainium.

## Research (recent arXiv / HF Papers ~Nov 29-30 focus)
- **Model-Driven Context Management (NVIDIA)**: Letting models manage their own context via API (in NOOA open harness) vs harness-driven summarization. Models that use it effectively gain accuracy, especially at tight budgets (e.g., GPT-6.1 from 21% → 56% on OfficeQA Pro v2 at 32K; Kimi with fewer tokens). Gains largest under constraints.
- **CoEvoBench**: Frontier LLMs (GPT-6 Astra best) can make strong first improvements to agent systems (model + harness co-evolution) in 24h sprints but struggle with recursive iteration/feedback loops. Co-evolution works better on interaction than long-horizon coding.
- **Parallel subagents study**: On coding/repo tasks, parallel subagents give only 1-5 point gains at 2.6-3.8x cost; single agent + simple prompts (e.g., double-check) or fresh sessions often recovers most gains cheaper.
- Ongoing: OS-Omni (computer-use agents trail humans on long-horizon cross-platform, especially iOS/macOS); Stable Gated DeltaNet-2 (recurrent state stability); agent memory (dual-polarity: failures broaden, successes sharpen); context engineering revisits; agent safety/monitors; visual reasoning via coding agents.
- Broader: Agent benchmarks, memory/context management, co-evolution limits, efficiency (ternary/looped/recurrent).

## Free GPUs, Hosting & Developer Tools
**Free / low-cost compute (as of Nov 30 2026):**
- **Kaggle Notebooks**: ~30 GPU hours/week on 2×T4 (sessions ≤12h). Most reliable free quota for experiments/fine-tuning. Phone verification. No card.
- Google Colab free: T4 when available, session/quota limits (not guaranteed).
- Hugging Face ZeroGPU: Short daily shared high-end GPU minutes (5 min free) for Gradio Spaces (PRO much more). Demo-oriented. RTX Pro 6000 Blackwell.
- Modal: $30 free credits/month on Starter.
- Lightning AI: Free credits / studios (up to ~50 GPU hours).
- E2B sandboxes: One-time $100 usage credits on Hobby (no card).
- Cloudflare Workers AI, Groq free tier, Google AI Studio (Gemini free tier including Hydrogen/Flash), OpenRouter free models, NVIDIA NIM free endpoints, ModelScope, Paperspace Gradient.
- Fireworks AI: Free training of Muse Glimmer 30B (SFT/DPO/RL) through Nov 30 (ends today).
- Startup/student programs: Thunder Compute $20, Anyscale $100 signup, GMI Cloud SCALE (up to $40k+), Runpod, Modal for Startups, NVIDIA Inception, Vast.ai match, Denvr AI, etc. InovIA Portugal supercomputing vouchers open.
- Local: llama.cpp, Unsloth GGUFs (Inkling, Bonsai ternary, Qwen), MLX. Strong options for consumer hardware. New EXL3/quant routes for sub-16GB Inkling.

**Hosting & tools:**
- Open weights gaining: Step 5 Preview / HungerG context, GigaChat 4, Nemotron Image, Ternary Bonsai, Ling family, Inkling Mini, ERNIE, Ming-Image.
- Coding/agent tools: Claude Code, OpenAI Codex, Cursor, GitHub Copilot, Devin, Google Antigravity, Cline, OpenCode/Qoder (HungerG testing). Multi-agent frameworks advancing.
- Inference: Strong support for new open models. Unsloth for local fine-tuning. TRL for distillation/SFT. FreeToken for pooling GPU+CPU+RAM.

## Trending Themes
- Efficient open local models: Ternary quantization (Bonsai ~6GB climbing hard), looped MoEs (Inkling Mini still dominant on HF), GGUF dominance for consumer hardware. Variants proliferating (3D-Coder, RingLoop, Verre).
- Stealth/early flagship testing (HungerG → Step 5) and open MoEs (ERNIE, Ling, GigaChat).
- Autoregressive / agentic image and video generation (Nemotron Pixel-as-Code, LTX-2.5, Kandinsky).
- Agent benchmarks, context management, and co-evolution limits (NVIDIA context API gains; CoEvoBench recursion wall; subagent cost/benefit).
- Recurrent/linear attention improvements (DeltaNet-2) for long context efficiency.
- Free/low-cost compute stable (Kaggle primary); local stacks remain key for privacy and cost. Fireworks promo ending. Always independently verify benchmarks, licenses, VRAM needs, and availability.

---
*Always verify latest benchmarks, pricing, VRAM needs, licenses, and availability on official sources (HF model cards, vendor blogs, arXiv, GitHub). Vendor-reported scores are not independent. Caution on unauthenticated claims and gated releases. For cyber/specialized models, access is often restricted. Community licenses may exclude regions or restrict commercial use.*
