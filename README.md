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

## Latest highlights (as of 2026-12-22)

- **OpenAI GPT-Ada** — Frontier model (Voyager) for chip design (RISC-V cores ~5x faster in sim), large coding (375k-line JS engine), and physics advances (M-theory, Standard Model).
- **Anthropic Claude Opus 5.6 / Sonnet 5.6** — Improved coding, spatial/visual reasoning, and computer use at same prices; new safeguards (some high-risk to older models).
- **DeepSeek V4.1 Flash 1214** — Still #1 HF trending; low-cost on Together AI ($0.24/$0.96), 16B-active MoE, MIT, strong agents. Trained on Huawei + Nvidia.
- **TaichuAI ZDTaichu5.1-4B** — Open 4B multimodal robotics model generating executable Python for robot control.
- **Meta Muse Glimmer 1.5** — Continuing strong as 30B dense open local agentic model (Apache 2.0, single GPU/Mac).
- **Mistral NemoChonk / NVIDIA Cascade-3** — Efficient open MoEs and coding specialists remain highly relevant.
- **Research** — Agent harness verification (vHarness), TwinEnv-Bench, FEAL lab exam, self-improving search (Cirrus), long-horizon trajectories; AASIST4, ARC-AGI-3D ongoing.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU (Blackwell 5min/day), Colab, Modal stable. Strong local stacks. Security alert on malicious agent skills.

See [CURRENT.md](CURRENT.md) for the full snapshot.
