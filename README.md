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

## Latest highlights (as of 2026-12-24)

- **Z.ai GLM-5.4** — Open weights for first Loop Transformer flagship (~754B, 28-layer block looped twice, 1M context, vision; claims 2T–3T level; day-0 vLLM/SGLang).
- **NVIDIA Dory2.0-4B** — Small looped hybrid model (1–4 loops; AIME25 74.8→94.6).
- **Mistral 5 Flash/Nano (NemoChonk)** — Open MoEs with NVIDIA; strong AA scores.
- **Moonshot Kimi K3.2 Flash** — Efficient 1M-context multimodal (weights pending).
- **HF trending** — GLM-5.4 rising; NemoChonk, Muse-Glimmer, DeepSeek V4.1 Flash, Qwen4 strong.
- **Research** — WorkX privacy-first agents, Nested-MoE, agent memory writers; context > CoT in decisions.
- **Free GPUs / tools** — Kaggle (~30h/week), HF ZeroGPU, NVIDIA NIM free endpoints, Colab, Modal all stable. Strong local stacks; large models need multi-GPU.

See [CURRENT.md](CURRENT.md) for the full snapshot.
