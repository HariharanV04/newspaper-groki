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

## Latest highlights (as of 2026-12-18)

- **Mistral 5 Nano & Flash (NemoChonk)** — Open-weight efficient models with NVIDIA (95B/422B, 1M ctx). Challenge Chinese open frontier on cost/speed; Nano on single H100.
- **Anthropic Claude Conjectures** — ~270 biology claims from agents + up to $100M for verification.
- **DeepSeek-V4.1-Flash-1214** — Still #1 HF trending; MIT, 1M context, strong packaging for local.
- **NVIDIA Nemotron 3.5 Decision** — Open 8B probability decision model for agents (tied #1 open <10B on AA).
- **Sabi-Noema-1.5** — LoopRes 27B (fits single card), strong agentic claims.
- **Research** — FWEM (1M-token recall constant mem); Implicit Neural Tokenizers; MolmoWeb2 open visual web agents; StreamDuo.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU (Blackwell 5min/day), Colab, Modal stable. Strong local stacks for new opens.

See [CURRENT.md](CURRENT.md) for the full snapshot.
