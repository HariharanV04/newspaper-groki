# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2026-12-19

---

## New Directions (Dec 18-19)

- **Single vs multi-agent efficiency**: Controlled comparisons show that a tuned single agent often matches or beats multi-agent systems on strong models (e.g. Sonnet 5, Gemini Flash) at up to 3x lower cost and latency. Multi-agent advantages appear more on older/weaker models.
- **Agent memory revocation**: Studies measuring residual content after source revocation in agent memory systems (Graphiti and similar still retain revoked material in many cases).
- **Self-induced livelock in agent harnesses**: Compaction/summarization can discard needed files, leading to cycles where agents re-read and re-compact, never progressing.
- **Local personal agents**: Evidence-grounded on-device agents (WeLA) and proposals for efficient secure assistants powered by large models on consumer devices (ESPA). On-device KV cache compression under contention.
- **Other**: Inference scaling with early stopping and shared prefixes; joint discrete diffusion; physics-grounded video generation; action model learning for generalized planning.
- HF Daily Papers and arXiv continue high volume on agents, robotics, world models, and efficient local inference.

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

[Prior sections and entries retained below for continuity. Prefer refining existing bullets over duplication.]
