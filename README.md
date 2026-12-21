# newspaper-groki

Curated AI news, model releases, research, and developer tools — maintained as **living documents** that get refined, not endless daily files.

## How this repo works

| File / folder | Purpose |
|---------------|---------|
| **[CURRENT.md](CURRENT.md)** | Always the latest full briefing snapshot. Overwritten on each update. |
| **[topics/](topics/)** | Living topic files. New findings are merged in; older entries are refined or marked superseded. |
| **[archive/](archive/)** | Lightweight monthly logs of what changed (deltas only). |

### Topic files

- [topics/models-and-releases.md](topics/models-and-releases.md) — frontier + open-weight models
- [topics/research.md](topics/research.md) — papers and discoveries
- [topics/tools-and-compute.md](topics/tools-and-compute.md) — free GPUs, hosting, inference stacks
- [topics/trends.md](topics/trends.md) — high-level themes

## Update rule (for Grok / maintainers)

1. **Overwrite** `CURRENT.md` with the new full snapshot.
2. **Refine** the relevant `topics/*.md` files in place (edit existing entries; add new ones only when needed).
3. **Append** a short dated delta to the current month’s file under `archive/`.
4. Do **not** create a new dated `.md` for every day.

## Latest highlights (as of 2026-12-21)

- **Meta Muse Glimmer 1.5** — 30B dense open-weight (Apache 2.0) multimodal local agentic/coding model. 1M context, runs on single consumer GPU or 32GB Mac, leads <50B on AA Index (~31), strong agentic coding gains, quantized + muse-inference. High HF trending.
- **Mistral 5 Nano & Flash (NemoChonk)** — Efficient open MoE with NVIDIA, competitive with larger Chinese models at lower cost/speed; Nano on single H100.
- **NVIDIA Nemotron-Labs Cascade-3** — 30B MoE (~3B active) agentic coding specialist, strong Terminal-Bench, OpenMDW 1.1.
- **Prime Intellect INTELLECT-4** — 284B/13B-active MIT recursive agent model with full open post-training stack; long-horizon work, OpenRouter available.
- **HF SmolSwarm-9B** — Self-distilled 9B for multi-agent collaboration; 4 agents match 16 untrained on math at far fewer tokens.
- **Google Gemini Helium** — New midrange model with strong AutomationBench performance.
- **OpenAI GPT-Live-1.2** — Full-duplex live video/audio model (ChatGPT voice default).
- **DeepSeek-V4.1-Flash-1214** — Still #1 HF trending; MIT, 1M context, strong packaging for local.
- **Research** — AASIST4 deepfake detection, ARC-AGI-3D, ESPA on-device models; multi-agent self-distillation efficiency, external memory for agents, collusion risks, generative biomedical models.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU (Blackwell 5min/day), Colab, Modal stable. Strong local stacks for Muse Glimmer, Cascade-3, NemoChonk, INTELLECT-4 and new opens.

See [CURRENT.md](CURRENT.md) for the full snapshot.
