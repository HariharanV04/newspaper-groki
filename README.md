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

## Latest highlights (as of 2026-12-13)

- **OpenAI GPT-6.3 Astra** — Native audio/video + persistent mode (>24h autonomous). Strong coding at low cost (AA Index 64, #2). 3x ChatGPT limits, same pricing. In Copilot.
- **ACE-Music-V1-Flash** — Local song generator on 8GB GPU, claims top vocals leaderboard. Rising on HF trending.
- **Dexter-1-0.8B** — Small VLA for computer use (watches screen, moves cursor) with MCP.
- **FM-Pochi-32B** — Fully open 32B reaching IMO medal level.
- **Inkling-2-Mini-Base**, **Clef 2**, **Bienenelfe-Mini** stages, **Ling-3.2-flash** — Additional open releases.
- **Qwen4-35B-A3B** — Continues #1 on HF trending. Multimodal MoE with excellent local support.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU (Blackwell), Modal ($30/mo) stable. Claude Duet out of preview; Midjourney V9.

See [CURRENT.md](CURRENT.md) for the full snapshot.
