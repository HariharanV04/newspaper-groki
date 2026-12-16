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

## Latest highlights (as of 2026-12-16)

- **DeepSeek-V4.1-Flash-1214** — #1 HF trending; MIT open weights, 1M context, coding gains; Unsloth/EXL3 packaging for local dual-GPU.
- **NVIDIA Nemotron 3.5 Decision** — Open 8B probability decision model for agents (~18ms latency).
- **Google Lyria 4 + Gemini Decision 2** — Editable music model; frontier decision model. Free Gemini Agent rolling out.
- **OpenPhysics-Bench** — Agents advance 30/41 open physics problems + 35 new verified results (HF #1 paper).
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU (Blackwell 5min/day), Colab, Modal stable. Diffusers.js browser diffusion; strong local stacks for DeepSeek/Qwen4.

See [CURRENT.md](CURRENT.md) for the full snapshot.
