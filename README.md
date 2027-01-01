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

## Latest highlights (as of 2027-01-01)

- **River AI River-1-Base** — 2.66T/52.8B-active open MoE base with 1M context; small-team trained on GB300s; largest downloadable open model.
- **Agnes AI Agnes 3.1 Flash & Pro** — Multimodal MoEs with 1M context, tool calling; Flash Apache-2.0 and practical to run.
- **xAI Grok 5 beta** — 1.8T looped transformer for engineering/coding; trained on 100T tokens.
- **inclusionAI LLaDA3.0-Air-Preview** — 124B-A5.5B MIT VLM with self-speculative decoding (3×+ speedups); strong benchmarks.
- **HF trending** — Neutrino-2, MiniCPM-o 5.5, Qwen4 variants, Muse-Glimmer, MAGI-2 strong.
- **Research** — WoRV-0 robot control from sim, agent self-evolution (Reelvolve), looped LMs (Dory2.0), physical understanding via code.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU, Modal, Colab, Inference.net grants stable. Fireworks free training through Jan 7.

See [CURRENT.md](CURRENT.md) for the full snapshot.
