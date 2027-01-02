# Tools & Compute

Living reference for free/low-cost GPUs, hosting, inference stacks, and developer tooling. Quotas and offerings change; update entries in place.

**Last refined:** 2027-01-02

---

## Free / Low-Cost GPU Access

| Provider | What you get | Notes / Limits |
|----------|--------------|----------------|
| Google Colab (free) | Hosted notebook, limited T4 (16GB) | Session limits (~12h); quota fluctuates; signed-out sees CPU/T4/v5e TPU |
| Kaggle Notebooks | 2×T4, ~30h/week (sometimes higher) | Phone verification; sessions ≤12h GPU; best reliable free quota for experiments |
| Hugging Face ZeroGPU | Shared RTX Pro 6000 Blackwell for Gradio Spaces | Short daily quota (~5 min free); demo-oriented. Free accounts can host limited ZeroGPU Spaces. PRO increases quota. |
| NVIDIA NIM / build.nvidia.com | Free endpoints for many open models (Nemotron, DeepSeek-V4.1-Flash, GLM, Muse, Gemma, Kimi, etc.) | OpenAI-compatible; NVIDIA Developer Program key (phone verification in supported countries). Rate limits vary. |
| Groq free tier | Fast inference on supported models (gpt-oss, Qwen3.8-27B, etc.) | Rate limits (e.g. 30 RPM / 1k RPD for coding models); no card |
| Google AI Studio / Gemini free | Flash/Hydrogen models (Gemini family + Omni), Gemma 4 | May train on prompts; usage per model; no card for free tier. Hydrogen available. |
| OpenRouter free | Limited free models / daily requests (Nemotron, Gemma, Inkling, various open MoEs, etc.) | Card-free options; ~50-1000 requests/day depending on plan |
| Cloudflare Workers AI | 10k neurons/day | Edge inference |
| SambaNova Cloud | Free use of hosted open models until payment method linked | Rate limits apply |
| Requesty / AIHubMix / other aggregators | Free model routes | Card-free free plans with daily quotas |
| Modal | $30 free compute credits/month | Starter plan, no monthly fee, GPU concurrency; startup programs available |
| Lightning AI | Free monthly compute / studios | Check current balances (e.g. up to ~30 credits / ~50 GPU hours on T4 + free Studio) |
| Daytona / E2B | $200 / $100 free compute for new accounts | Sandboxes for AI agents; no card |
| AMD Developer Cloud | Complimentary credits on Instinct (e.g. MI300X) | Approved developers via AI Developer Program |
| IteraCompute / others | Free token routes | No card for some; rate limited |
| NVIDIA Run:ai (open-sourced) | Full GPU orchestration (Apache 2.0) | Self-host; supply own K8s/GPUs |
| Startup programs | Credit grants | Vary (e.g. Inference.net up to $10k for open-source AI, Hostkey GPU grants, Novita, Google/AWS/Microsoft, GMI Cloud, fal, Together AI, Baseten, Runpod, Modal for Startups, NVIDIA Inception, Vast.ai match open). |
| RunPod / Vast.ai / Lambda / Nebius | Cheap spot / on-demand GPUs | H100 ~$3.8-4.5/hr typical; H200 competitive; Shadeform marketplace from low rates |
| **Together AI Preemptible** | Same NVIDIA GPUs as on-demand at flat 50% rate | Interruptible; 5-min drain/SIGTERM for checkpoint; auto-refill; sub-hourly billing. For training/batch/sweeps. K8s/Slurm. |
| **Hostinger GPU Hosting** (ongoing) | Hourly pay-as-you-go single Nvidia GPUs | From low rates, no subscription, integrated dashboard, dedicated or shared, storage included. For solo developers. |
| Leafcloud (emerging) | Free Blackwell slices (waitlist) | Planned monthly hours for RTX PRO 6000 slices |
| SageMaker Studio Lab | Limited GPU hours | Approved accounts |
| ModelScope / Baidu AI Studio / Paperspace Gradient | Additional free quotas / public GPU notebooks | Check current daily/one-time limits |
| **Fireworks AI** | Free training runs on select models | Inkling 2 Small and GLM-5.3-Flash free training through Jan 7, 2027 |
| **Inference.net** | Up to $10k free compute | Grants for developers/researchers on open-source AI projects (added late Dec 2026). |

**Notes (Jan 2):** Free GPU landscape remains stable. Kaggle continues as the most reliable weekly quota for training/experiments. Hugging Face ZeroGPU on Blackwell is excellent for short high-VRAM demos. NVIDIA NIM free endpoints cover many large open models. Inference.net grants expand free options for open projects. Day-0 local support (llama.cpp / Ollama / Unsloth / MLX / vLLM / SGLang / custom engines) is strong for efficient models (Agnes Flash, MiniCPM-o 5.5, Marlin, Neutrino-2, Muse Glimmer, and related). Largest models (River-1-Base, Arcee Neo-Flash, Agnes Pro, LLaDA Air, MAGI-2) need multi-GPU or API; compressed/quant versions practical on consumer hardware. **Security:** Always verify third-party agent skills and tools.

## Hosting & Serving

- Strong day-0 support continues for recent opens: Agnes 3.1 Flash, LLaDA3.0-Air-Preview / LLaDA3.0-Live (SGLang), MAGI-2, MiniCPM-o 5.5 (vLLM-Omni/SGLang-Omni/llama.cpp-omni), Marlin, Ling-3.3-flash (SGLang/vLLM), Hy4.1-flash, GLM-5.4, Muse Glimmer 1.5, DeepSeek V4.1 Flash, Qwen4 variants, Xing4.1-Flash. Neo and River bases primarily for multi-GPU research/fine-tuning.
- Local stacks (llama.cpp, Ollama, Unsloth GGUFs, MLX, vLLM-Omni, Abyss) critical for edge and privacy use of new small/efficient models. Agnes Flash, MiniCPM-o and Marlin especially practical on Apple Silicon / consumer GPUs.
- HF Spaces + ZeroGPU remain the best free high-end demo path.
- Diffusers continue advancing local and browser generation paths.
- Coding agents and design tools: Verify third-party skills and MCP integrations. HF speech-to-speech for local voice agents.

[Prior detailed entries retained below for continuity. Edit in place when offerings change.]
