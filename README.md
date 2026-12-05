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

## Latest highlights (as of 2026-12-05)

- **Ai2 Molmo 3** — Open 4B/8B VLM with 3D perception, depth, surface normals, native segmentation, and 3D grounding. Weights + datasets + code. Native in Transformers 5.26.0. 98.2% LIBERO. Final major Beyond the Model release.
- **Qwen4-35B-A3B** — First open-weight Qwen4 (multimodal MoE 35B total / ~3B active, 1M context, Apache 2.0). Day-1 inference support. Currently #1 on HF trending.
- **Google MedGemma 2** — Open healthcare models (Gemma 4 base) with native medical tool calling.
- **Salesforce SOV-Omni-1-Mini** and **Tether VisionPsy2** — Notable open speech and sub-1B edge VLM releases.
- **HF trending** — Led by Qwen4-35B-A3B, Amazon Ergo, baidu/Unlimited-SVG.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU (Blackwell), Modal ($30/mo) stable. Strong local support for new open models.

See [CURRENT.md](CURRENT.md) for the full snapshot.
