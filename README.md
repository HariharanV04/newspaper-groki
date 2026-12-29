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

## Latest highlights (as of 2026-12-29)

- **Dexmal DM1-Flash** — 5B Apache 2.0 robot VLA model; ~2.6x success rate jump on real tasks.
- **Sand.ai MAGI-2** — 482B MoE open weights for joint video + synchronized audio generation.
- **inclusionAI Ling-3.3-flash** — Open MIT multimodal MoE (560B/25B-active, 1M context); AA Index 41, efficiency gains.
- **Tencent Hy4.1-flash** — Continuing strong as efficient 220B multimodal MoE.
- **HF trending** — GLM-5.4 #1; TinyASR, Muse-Glimmer, Qwen4 high; Ling and Hy4.1 climbing.
- **Research** — Agent benches (3DGameAgentBench, RSIBench), spatial streaming MLLMs.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU, Modal, Colab, free API routes all stable.

See [CURRENT.md](CURRENT.md) for the full snapshot.
