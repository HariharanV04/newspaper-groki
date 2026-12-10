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

## Latest highlights (as of 2026-12-10)

- **Sophon-Realtime-v2-29B** — Full-duplex audio model (Apache-2.0). Single checkpoint for speaking + private reasoning.
- **Kairos 3.2** — Open world-action model from 200k hours egocentric human video. Tops multiple embodied benchmarks. On-device capable.
- **MiniCPM5-15B-A2.5B** — On-device agent model hitting IMO/CMO gold-medal level. Strong local agent support.
- **Meta Universal Brain Model** — Unified neuroimaging encoder (EEG/MEG/fMRI/etc.). Tops NeuralBench.
- **Qwen4-35B-A3B** — Continues #1 on HF trending. Multimodal MoE (35B/~3B active, 1M context, Apache 2.0) with excellent local support.
- **LOrE** — New training method for orchestrating exploration; large gains on hard proof benchmarks.
- **HF trending** — Led by Qwen4 variants, Ergo, MiniCPM5, Unlimited-SVG, etc.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU (Blackwell), Modal ($30/mo) stable. Strong local support for new open models.

See [CURRENT.md](CURRENT.md) for the full snapshot.
