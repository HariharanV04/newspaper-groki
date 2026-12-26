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

## Latest highlights (as of 2026-12-26)

- **inclusionAI Ling-3.3-flash** — Open MIT multimodal MoE (560B/25B-active, 1M context); strong AA Index jump.
- **Tencent Hy4.1-flash** — Open 220B MoE (~12B active, Engram, 1M context, vision); day-0 vLLM/SGLang.
- **Fermion Neutrino-2** — Extreme compression (~4.8GB for 26B looped model); runs on 16GB M5 Air.
- **Z.ai GLM-5.4** — Continuing strong as first open Loop Transformer flagship.
- **HF trending** — Muse-Glimmer-1.5-30B #1; GLM-5.4 rising; Neutrino-2 climbing.
- **Research** — RSIBench (agents improve own harnesses), 3DGameAgentBench, MoRA-World (robot success 18%→66%).
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU, Modal, Colab, free API routes all stable. Strong local stacks; large models need multi-GPU, compressed ones on consumer hardware.

See [CURRENT.md](CURRENT.md) for the full snapshot.
