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

## Latest highlights (as of 2026-12-01)

- **Ai2 Olmicro** — Five fully open hybrid base models (275M–2.7B, 80% Gated DeltaNet + 20% attention, 64K context) with data, code, and 1,707 checkpoints. 2.7B matches SmolLM3 3B with half the tokens. First of Beyond the Model series. Apache 2.0 on HF.
- **HF Fall 2026 State of Open Source** — Open models trail proprietary by months at ~1/10 cost. Qwen3.8-27B fastest likes ever. Chinese labs dominate top liked; coding/agents close, science lags.
- **HF Official Benchmarks Daily** — 65 boards, 1,589 entries. New finance_agent #1: DeepSeek-V4.1-Flash. Leading orgs: FINAL-Bench (11 #1s), moonshotai (6), zai-org (6).
- **Inkling 2 Mini** (Thinking Machines) — Still #1 trending on HF. Open Apache looped MoE; Ternary-Bonsai-2.5-27B-GGUF also high (local ~6GB).
- **Research** — Olmicro tech report + ongoing agent context management and co-evolution papers.
- **Free APIs / GPUs** — Kaggle (~30h/week), Modal ($30/mo), E2B ($100), HF ZeroGPU, Colab, Lightning, NVIDIA NIM, Groq, Gemini AI Studio, OpenRouter, Cloudflare.

See [CURRENT.md](CURRENT.md) for the full snapshot.
