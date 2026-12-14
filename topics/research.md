# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2026-12-14

---

## New Directions (Dec 13-14)

- **CMU Structured Agent Distillation**: Splits ReAct trajectories into reasoning and action spans with separate KL losses + gradient projection. Small student agents retain teacher-level decision quality under compression (+4.3% success on ALFWorld for 120M). Accepted AAMAS 2026.
- **Mini-Frontier-Lab** (arXiv:2612.17333): Agents attempt full AI research automation including training LLMs from scratch, but reach expert thresholds on only ~1-3.4% of tasks. Highlights limits of current recursive self-improvement.
- **Ai2 MolmoAct2**: Open robot action reasoning with 720h dual-arm data. Strong on embodied benchmarks (63.8% avg).
- **ETA0-27B**: Open look-think-act-check robot arm control model (~80% sim success).
- **HF Daily Papers**: 3D Coding survey remains high; PyRUA-Coder (real-time open-world robot-use agent); latent knowledge in foundation models.
- **Meta Universal Brain Model**: Encoder for five types of brain signals / neuroimaging.
- Ongoing: agent harnesses (Harness² rule screening without weight changes), belief-grounded skill retrieval (B-MEM), video consistency (Object Anchor), multimodal search benchmarks.

## New Directions (Dec 12-13)

- **OpenAI GPT-6.3 Astra**: Native multimodal (audio/video as tokens) + persistent mode enables long-horizon autonomous work (>24h), lifting hard math research scores. Cost-efficient frontier coding performance.
- **FM-Pochi-32B**: First fully open 32B LLM (weights + data + code + checkpoints) to reach IMO medal level. Enables study of emergent math reasoning.
- **Mini-Frontier-Lab**: Agents can attempt full AI research automation including training LLMs from scratch, but reach expert thresholds on only ~3.4% of tasks. Highlights limits of current RSI.
- **Diffusion LLMs (ZAYA1.5, SC-dLLM)**: Self-speculative / block drafting + verification delivers speedups without separate draft models while preserving distribution.
- **Dexter-1-0.8B**: Small VLA for screen understanding and cursor control with MCP. Advances practical computer-use agents.
- **Bienenelfe-Mini stages**: Full publication of training stages for small MoE enables recipe research.
- Ongoing high activity: agentic systems, physical video generation, 3D coding/representations (top HF Daily Papers), belief-grounded skill retrieval.

[Prior sections and entries retained below for continuity. Prefer refining existing bullets over duplication.]
