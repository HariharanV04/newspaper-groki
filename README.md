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

## Latest highlights (as of 2026-12-19)

- **Meta Muse Glimmer 1.5** — 30B dense open-weight (Apache 2.0) multimodal local agentic/coding model. 1M context, runs on single consumer GPU or 32GB Mac, leads <40B on AA Index (~31), strong agentic coding gains, quantized + muse-inference.
- **Google Gemini Helium** — New midrange model with strong AutomationBench performance.
- **OpenAI GPT-Live-1.2** — Full-duplex live video/audio model (ChatGPT voice default).
- **Mistral 5 Nano & Flash (NemoChonk)** — Efficient open MoE with NVIDIA, competitive with larger Chinese models at lower cost/speed; Nano on single H100.
- **DeepSeek-V4.1-Flash-1214** — Still #1 HF trending; MIT, 1M context, strong packaging for local.
- **Research** — Single vs multi-agent efficiency, agent memory revocation, harness livelock, local personal agents.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU (Blackwell 5min/day), Colab, Modal stable. Hostinger hourly single GPUs. Strong local stacks for Muse Glimmer and new opens.

See [CURRENT.md](CURRENT.md) for the full snapshot.
