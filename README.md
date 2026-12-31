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

## Latest highlights (as of 2026-12-31)

- **inclusionAI LLaDA3.0-Air-Preview** — 125B-A5.5B MIT vision-language MoE with block-diffusion self-speculative decoding (3×+ speedups); strong AIME/GPQA/Terminal-Bench scores.
- **OpenBMB MiniCPM-o 5.5** — 35B-A3B Apache-2.0 full-duplex omni-modal agent (live video+audio + tools); runs on M4 iPad.
- **China Telecom Xing4.1-Flash** — 285B/17B-active Apache-2.0 MoE for agentic coding, 1M context, Ascend-trained.
- **Qwen-Image-3.5** — API model for consistent 100+ round image editing with multi-reference control.
- **HF trending** — TinyASR #1; MiniCPM-o rising fast; MAGI-2, Ling-3.3-flash, GLM-5.4 strong.
- **Research** — Agents rewriting model weights, GWM-Elysium world models, cost-aware agentic planning (DECAF), SQL action spaces.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU, Modal, Colab, free API routes all stable. Fireworks free training through Jan 7.

See [CURRENT.md](CURRENT.md) for the full snapshot.
