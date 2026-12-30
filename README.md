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

## Latest highlights (as of 2026-12-30)

- **OpenBMB MiniCPM-o 5.5** — 35B-A3B Apache-2.0 full-duplex omni-modal agent (live video+audio + tools); runs on M4 iPad.
- **inclusionAI LLaDA3.0-Live** — Full-duplex speech-to-speech (7.9B MoE); top HF Daily Papers.
- **Sand.ai MAGI-2** — 482B MoE open weights for joint video + synchronized audio.
- **Simeron Marlin-4B** — Efficient recurrent KV memory model (~2.6 GB Q4, strong local tok/s).
- **HF Diffusers 0.44.0** — Ideogram 4.6, experimental serve CLI, quantization, hybrid parallelism.
- **HF trending** — TinyASR #1; GLM-5.4 #2; MAGI-2 and MiniCPM-o rising.
- **Research** — LLaDA paper, GWM-Elysium world models, Coding-WAM robot success lift.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU, Modal, Colab, free API routes all stable. Fireworks free training through Jan 7.

See [CURRENT.md](CURRENT.md) for the full snapshot.
