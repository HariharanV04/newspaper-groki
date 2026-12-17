# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2026-12-17

---

## New Directions (Dec 16-17)

- **Theta**: Foundation model of neural networks. Family of transformer autoencoders (200M, 1B, 3B) pretrained on 170B weight tokens from 50,000 open-weight models. Encodes arbitrary network weights into a smooth 2× compressed latent and decodes back to functional weights.
- **360°-JEPA**: Simple latent-prediction adapter over frozen DINOv3 for 360° panoramic geometry and semantics. Improves performance with no inference-cost change.
- **OpenResearch Intelligence Index** (alphaXiv): Composite index tracking end-to-end autoresearch (science tasks + post-training + literature relevancy). Current Pareto: DeepSeek V4.1 Flash (lowest cost), GPT-6.1 Sol, Opus 5.5.
- **HiDream Video** series and related world/action / physical intelligence papers continue high community upvote on HF Daily Papers.
- Ongoing: agent harness minimalism, recursive multi-agent systems, self-evolving post-training (Sage Evolve), multi-agent zero-trust cyber frameworks.

## New Directions (Dec 15-16)

- **OpenPhysics-Bench** (arXiv:2612.18501, HF Daily Papers #1): 50 verifiable physics research tasks (41 open). 1,200 agent runs (6h each) advanced 30/41 open problems and yielded 35 new verified results (quantum codes, three-body orbits, charge equilibria). Stronger on proofs/certified work. Programmatic + expert verification.
- **ArtRL (Meta / Berkeley / Princeton)**: In-loop coding agent rewrites tasks lacking signal. Lifts Qwen3.5-9B Terminal-Bench 2.1 from 22.2% → 40.2% (vs fixed RL). Scales to larger models.
- **NexTron**: GPU-agnostic frontier training engine introducing new training paradigm claims.
- Ongoing: Verified GPU kernels (KCert), agent decision models, world models, robotics.

## New Directions (Dec 13-14)

- **CMU Structured Agent Distillation**: Splits ReAct trajectories into reasoning and action spans with separate KL losses + gradient projection. Small student agents retain teacher-level decision quality under compression (+4.3% success on ALFWorld for 120M). Accepted AAMAS 2026.
- **Mini-Frontier-Lab** (arXiv:2612.17333): Agents attempt full AI research automation including training LLMs from scratch, but reach expert thresholds on only ~1-3.4% of tasks. Highlights limits of current recursive self-improvement.
- **Ai2 MolmoAct2**: Open robot action reasoning with 720h dual-arm data. Strong on embodied benchmarks (63.8% avg).
- **ETA0-27B**: Open look-think-act-check robot arm control model (~80% sim success).
- **HF Daily Papers**: 3D Coding survey remains high; PyRUA-Coder (real-time open-world robot-use agent); latent knowledge in foundation models.
- **Meta Universal Brain Model**: Encoder for five types of brain signals / neuroimaging.
- Ongoing: agent harnesses (Harness² rule screening without weight changes), belief-grounded skill retrieval (B-MEM), video consistency (Object Anchor), multimodal search benchmarks.

[Prior sections and entries retained below for continuity. Prefer refining existing bullets over duplication.]
