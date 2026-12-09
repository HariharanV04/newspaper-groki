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

## Latest highlights (as of 2026-12-09)

- **OmAI VLX-Decide** — Edge-native multimodal for physical AI. 27B tops MADI 85.9; latency to 97ms. Open on HF/GitHub.
- **NVIDIA Nemotron-Cascade** — NeurIPS 2026 Best Paper. 14B sequential Cascade RL model outperforms larger teachers on coding; IOI silver. Checkpoints on HF. Sigma diffusion model also open.
- **Spirit AI Spirit v1.8** — Open embodied foundation model with superior data efficiency (500h beats prior 5000h). Strong zero-shot robotics results. Weights + code open.
- **Ai2 SPECTER3** — Scientific embedding family (270M-4B, Apache 2.0) beating SPECTER2 on HF.
- **Qwen4-35B-A3B** — Continues #1 on HF trending. Multimodal MoE (35B/~3B active, 1M context, Apache 2.0) with excellent local support.
- **HF trending** — Led by Qwen4 variants, Amazon Ergo, Unlimited-SVG, etc.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU (Blackwell), Modal ($30/mo) stable. Strong local support for new open models.

See [CURRENT.md](CURRENT.md) for the full snapshot.
