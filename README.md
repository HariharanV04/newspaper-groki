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

## Latest highlights (as of 2026-12-02)

- **Ai2 DR Tulu 2** — Open 4B deep research agent trained in simulated environments (DR-Anything). SOTA open DR on 9/10 benchmarks; no sim-to-real gap. Full open (weights, code, envs). Second of Beyond the Model series.
- **Amazon Ergo** — First open-weight model from Amazon (1.1T/55B active MoE, 1M context) for coding/agents on HF under custom license.
- **Google CellGemma** — Open foundation model for predicting cell responses to drugs/genetics.
- **NVIDIA Nemotron 4** — Announced Super (efficient agents), robotics GR00T 2, physical AI models, etc.
- **Ai2 Olmicro** — Five fully open hybrid base models (275M–2.7B) with full transparency (data, code, checkpoints).
- **HF Fall 2026 report** — Open models trail proprietary by 2-5 months at ~1/10 cost; coding/agents strong, science lags; Chinese labs dominate likes.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU, Modal ($30/mo) stable. Local GGUF/Unsloth strong for Inkling, Bonsai, etc.

See [CURRENT.md](CURRENT.md) for the full snapshot.
