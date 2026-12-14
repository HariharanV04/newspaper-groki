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

## Latest highlights (as of 2026-12-14)

- **OpenAI GPT-6.3 Astra** — Continues leading: native audio/video + persistent mode (>24h), tops Terminal-Bench 4.1 at low cost, high Agent/BenchLeader scores. 3x limits, in Copilot/Amp.
- **Qwen4 quant wave** — Basalt single-file Blackwell packs + QUASAR-QAT GGUFs claiming near-BF16 quality. Still #1 on HF trending.
- **Robotics** — Ai2 MolmoAct2 (action reasoning + dataset), Shanghai ETA0-27B open robot arm control, HF Microduck robots shipping.
- **Research** — CMU Structured Agent Distillation; Mini-Frontier-Lab low expert success on full automation; 3D Coding top HF papers.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU (Blackwell), Modal ($30/mo) stable. Strong local stacks (Unsloth, llama.cpp, etc.).

See [CURRENT.md](CURRENT.md) for the full snapshot.
