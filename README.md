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

## Latest highlights (as of 2026-12-11)

- **Zyphra ZAYA1.5-8B-Diffusion** — Apache 2.0 self-speculative diffusion LM. 61.1% SWE-bench Verified, up to 2.1× faster decoding.
- **Theta** — First foundation model of neural-network weights (3B autoencoder). Compresses and reconstructs models.
- **Liquid AI LFM3** — Six open 2B-class multimodal edge models from one backbone. Strong on-device performance.
- **Nanbeige4.3-3B** — Tops open-weight models under 20B on AA Intelligence Index. Strong coding/reasoning.
- **Kakao Kanana-2-o-1.3b** — On-device omnimodal (text/image/audio). Commercial-friendly.
- **FreeGround** — Continuous 3D free-space grounding, +22 pts over GPT-6 tools.
- **Qwen4-35B-A3B** — Continues #1 on HF trending. Multimodal MoE with excellent local support.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU (Blackwell), Modal ($30/mo) stable. Strong local support for new open models.

See [CURRENT.md](CURRENT.md) for the full snapshot.
