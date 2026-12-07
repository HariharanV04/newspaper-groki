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

## Latest highlights (as of 2026-12-07)

- **Black Forest Labs FLUNG 8B** — Language flow model (variational flow matching) trained from scratch on ~1T open tokens. Parallel 128-token decoding, competitive with discrete diffusion, distillable for speedups. Weights on HF (CC BY-NC). Growing discussion as alternative paradigm.
- **Ai2 DR Tulu 2** — Open 4B deep research agent trained in simulated environments; SOTA open on 9/10 benchmarks, near much larger models. Full open release.
- **Qwen4-35B-A3B** — Continues #1 on HF trending. Multimodal MoE (35B/~3B active, 1M context, Apache 2.0) with FP8/GGUF support. Native in Transformers v5.26.0.
- **NASA BridgeRNA** — Open gene-expression foundation model on HF for spaceflight/cancer research.
- **HF trending** — Led by Qwen4-35B-A3B, Amazon Ergo, baidu/Unlimited-SVG, Inkling-2-Mini.
- **Free GPUs / tools** — Kaggle (~30h/week), Colab, HF ZeroGPU (Blackwell), Modal ($30/mo) stable. Strong local support for new open models. Research: Freehand minimal harness, PocketRL efficient RL.

See [CURRENT.md](CURRENT.md) for the full snapshot.
