# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2026-12-11

---

## New Directions (Dec 10-11)

- **Zyphra ZAYA1.5-8B-Diffusion**: Self-speculative diffusion decoding delivers high SWE-bench scores at small active parameter count with large speedups. Demonstrates practical diffusion LM path for coding/agentic tasks.
- **Theta (WeightSpace Labs)**: First foundation model treating neural-network weights as a data modality. Enables compression, reconstruction, and generation of model weights. Opens weight-space editing and analysis research.
- **Liquid AI LFM3**: Efficient multimodal backbone with gated short convolutions. Strong edge performance across modalities from a shared small model. Highlights data efficiency and on-device viability.
- **Nanbeige4.3-3B**: On-policy distillation for compact strong agents. Looped transformer reaches top sub-20B open-weight intelligence scores with long context.
- **FreeGround**: Continuous 3D free-space grounding from multi-view scenes. Large gains over tool-augmented frontier models. Advances language-to-3D density mapping for robotics/spatial reasoning.
- **Kakao Kanana-2-o-1.3b**: On-device omnimodal processing (text/image/audio) at 1.3B scale with commercial license. Strong specialized language performance.
- Ongoing high activity: agentic systems (Mini-Frontier-Lab on automating research), non-AR generation, 3D reconstruction, scientific agent evaluation.

## Agents, Harnesses & Efficiency (Dec 8-9 focus)

- **OmAI VLX-Decide (~Dec 8)**: Edge-native multimodal model completing the perception-to-decision-to-action loop. Direct-scoring design cuts edge decision latency from over 2,000ms to 97ms. 27B tops MADI benchmark at 85.9. Open-sourced on HF/GitHub.
- **Nemotron-Cascade (NVIDIA, NeurIPS 2026 Best Paper)**: Sequential domain-wise Cascade RL (SFT → RLHF → IF → Math → Code → SWE) yields 14B model that outperforms 671B DeepSeek-R1-0528 on LiveCodeBench and reaches IOI 2025 silver. Demonstrates domain-sequential training preserves and improves skills. Open checkpoints and data.
- **Spirit v1.8 (Spirit AI, ~Dec 7-8)**: Embodied foundation model with superior data efficiency — lower prediction error with 500h pretraining than prior v1.5 with 5,000h. Steeper scaling via data quality/diversity. Strong zero-shot robotics results (Moz1 40.4%).
- **Ai2 SPECTER3 (~Dec 8)**: Scientific/patent embedding family (270M-4B) trained on SPECTER-Bench, outperforming SPECTER2. Apache 2.0 on HF. Supports whole-paper contexts.
- **Meta Mini-Frontier-Lab (~Dec 6-8)**: Benchmark giving agents 8 GPUs and open-ended LLM training tasks. Best agents reach expert performance bar on only ~3.4% of attempts (2/58). Highlights current limits of full agentic automation of model training.
- **Freehand (Microsoft, ~Dec 6-7)**: Minimal general-purpose agent harness giving the model a shell, its own memory, and a cost meter. Outscores first-party harnesses by ~5.1 pts at 49% lower cost on frontier models.

[Prior sections and entries retained below for continuity. Prefer refining existing bullets over duplication.]
