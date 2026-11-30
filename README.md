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

## Latest highlights (as of 2026-11-30)

- **StepFun HungerG claimed as early Step 5** — Stealth model (strong on OpenCode/Qoder) officially identified as early test of Step 5 flagship (600B/27B active MoE, 1M context; Preview open weights). Step 5 imminent.
- **HF Official Benchmarks Daily** — 65 boards, 1,589 entries. New finance_agent #1: DeepSeek-V4.1-Flash. Leading orgs: FINAL-Bench (11 #1s), moonshotai (6), zai-org (6).
- **Inkling 2 Mini** (Thinking Machines) — Still #1 trending on HF. Open Apache looped MoE; new variants (3D-Coder, RingLoop, Verre, EXL3 under 16GB) and massive GGUF downloads. Ternary-Bonsai-2.5-27B-GGUF also high (local ~6GB).
- **Research** — NVIDIA model-driven context management gains accuracy at tight budgets; CoEvoBench shows LLMs make strong first agent improvements but struggle with recursive co-evolution; parallel subagents low ROI.
- **Ongoing open models** — ERNIE-5.5-Flash-Preview, Ling-3.2-air, Nemotron Image, GigaChat 4, LTX-2.5, OCRia-nano-1.
- **Free APIs / GPUs** — Kaggle (~30h/week), Modal ($30/mo), E2B ($100), HF ZeroGPU, Colab, Lightning, NVIDIA NIM, Groq, Gemini AI Studio, OpenRouter, Cloudflare. Fireworks free training ends Nov 30.

See [CURRENT.md](CURRENT.md) for the full snapshot.
