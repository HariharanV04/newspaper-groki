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

## Latest highlights (as of 2026-12-23)

- **Moonshot Kimi K3.2 Flash** — First Flash model (1M context, native image/video, optimized for Huawei/Alibaba chips; low cost; API + weights soon).
- **Mistral 5 Flash/Nano (NemoChonk)** — Open MoEs with NVIDIA; Flash highest open AA Index outside China + strong cyber.
- **Ant Group Ichnia-base** — 35B MoE research-loop agent model.
- **HF trending** — NemoChonk-Nano #1, then Muse-Glimmer-1.5, DeepSeek-V4.1-Flash-1214, Qwen4-35B-A3B.
- **Research** — GPT-6.3-Astra agent builds superior chip design tools; Datum-4B matches large robotics models at tiny compute; harnesses for constrained reasoning.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU, NVIDIA NIM free endpoints, Colab, Modal all stable. Strong local stacks.

See [CURRENT.md](CURRENT.md) for the full snapshot.
