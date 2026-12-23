# Tools & Compute

Living reference for free/low-cost GPUs, hosting, inference stacks, and developer tooling. Quotas and offerings change; update entries in place.

**Last refined:** 2026-12-23

---

## Free / Low-Cost GPU Access

| Provider | What you get | Notes / Limits |
|----------|--------------|----------------|
| Google Colab (free) | Hosted notebook, limited T4 (16GB) | Session limits (~12h); quota fluctuates; signed-out sees CPU/T4/v5e TPU |
| Kaggle Notebooks | 2×T4, ~30h/week (sometimes higher) | Phone verification; sessions ≤12h GPU; best reliable free quota for experiments |
| Hugging Face ZeroGPU | Shared RTX Pro 6000 Blackwell for Gradio Spaces | Short daily quota (~5 min free); demo-oriented. Free accounts can host limited ZeroGPU Spaces. PRO increases quota. |
| NVIDIA NIM / build.nvidia.com | Free endpoints for many open models (Nemotron, DeepSeek-V4.1-Flash, GLM, Muse, Gemma, Kimi K3.1 Pro, etc.) | OpenAI-compatible; NVIDIA Developer Program key (phone verification in supported countries). Rate limits vary. |
| Groq free tier | Fast inference on supported models (gpt-oss, Qwen3.8-27B, etc.) | Rate limits (e.g. 30 RPM / 1k RPD for coding models); no card |
| Google AI Studio / Gemini free | Flash/Hydrogen models (Gemini family + Omni), Gemma 4 | May train on prompts; usage per model; no card for free tier. Hydrogen available. |
| OpenRouter free | Limited free models / daily requests (Nemotron, Gemma, Inkling, Ling-3.2-flash 1M free, etc.) | Card-free options; ~50-1000 requests/day depending on plan |
| Cloudflare Workers AI | 10k neurons/day | Edge inference |
| SambaNova Cloud | Free use of hosted open models until payment method linked | Rate limits apply |
| Requesty / AIHubMix / other aggregators | Free model routes | Card-free free plans with daily quotas |
| Modal | $30 free compute credits/month | Starter plan, no monthly fee, GPU concurrency; startup programs available |
| Lightning AI | Free monthly compute / studios | Check current balances (e.g. up to ~30 credits / ~50 GPU hours on T4 + free Studio) |
| Daytona / E2B | $200 / $100 free compute for new accounts | Sandboxes for AI agents; no card |
| AMD Developer Cloud | $100 complimentary credit on Instinct MI300X | Approved developers via AI Developer Program |
| IteraCompute / others | Free token routes (e.g. up to 30M tokens/month Auto on open models) | No card for some; rate limited |
| NVIDIA Run:ai (open-sourced) | Full GPU orchestration (Apache 2.0) | Self-host; supply own K8s/GPUs |
| Startup programs | Credit grants | Vary (e.g. Inference.net up to $10k, Hostkey GPU grants, Novita, Google/AWS/Microsoft, GMI Cloud, fal, Together AI, Baseten, etc.). Denvr AI, Runpod Growth, Modal for Startups, NVIDIA Inception, Vast.ai match open. |
| RunPod / Vast.ai / Lambda / Nebius | Cheap spot / on-demand GPUs | H100 ~$3.8-4.5/hr typical; H200 ~$4.41/hr (Vast.ai, slightly down); Shadeform marketplace from ~$2.73/hr H100 |
| **Together AI Preemptible** | Same NVIDIA GPUs as on-demand at flat 50% rate | Interruptible; 5-min drain/SIGTERM for checkpoint; auto-refill; sub-hourly billing. For training/batch/sweeps. K8s/Slurm. |
| **Hostinger GPU Hosting** (ongoing) | Hourly pay-as-you-go single Nvidia GPUs | From low rates (~$0.42/hr+), no subscription, integrated dashboard, dedicated or shared, storage included. For solo developers. |
| Leafcloud (emerging) | Free Blackwell slices (waitlist) | 50h/month planned for RTX PRO 6000 slices |
| SageMaker Studio Lab | Limited GPU hours | ~4h/day approved accounts |
| ModelScope / Baidu AI Studio / Paperspace Gradient | Additional free quotas / public GPU notebooks | Check current daily/one-time limits |

**Notes (Dec 23):** Free GPU landscape remains stable. Kaggle continues as the most reliable weekly quota for training/experiments. Hugging Face ZeroGPU on Blackwell is excellent for short high-VRAM demos. NVIDIA NIM free endpoints now cover more large models (including Kimi K3.1 Pro). Day-0 local support (llama.cpp / Ollama / Unsloth / MLX / vLLM / muse-inference) is strong for Muse Glimmer 1.5, DeepSeek-V4.1-Flash, Qwen4, NemoChonk, and upcoming Kimi K3.2 Flash weights. 30B-class models increasingly practical on consumer hardware. **Security:** Campaign of malicious agent skills on skills.sh dropping infostealers — always verify sources.

## Hosting & Serving

- Strong day-0 support continues for recent opens: Muse Glimmer 1.5 (muse-inference + major stacks), DeepSeek V4.1 Flash (Unsloth/EXL3), Qwen4 variants, Nemotron Cascade, Mistral NemoChonk, etc. Kimi K3.2 Flash weights expected soon.
- Local stacks (llama.cpp, Ollama, Unsloth GGUFs, MLX, muse-inference, eomoe) critical for edge and privacy use of new small/efficient models. Ternary builds may need special loaders.
- HF Spaces + ZeroGPU remain the best free high-end demo path.
- Browser-native: Diffusers.js (WebGPU diffusion from Hub).
- Coding agents: GitHub Copilot cloud computer use; free Gemini Agent; OpenAI Skydive (Mac); Claude Code / others; evaluation tools for trajectories. Verify third-party skills.

[Prior detailed entries retained below for continuity. Edit in place when offerings change.]
