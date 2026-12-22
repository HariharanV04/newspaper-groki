# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2026-12-22

---

## New Directions (Dec 22)

- **Agent harness verification (vHarness)**: First formalization of a real agent harness (e.g. DeepSeek-style) via microkernel architecture for verification.
- **TwinEnv-Bench**: Counterfactual evaluation of reactive and proactive environment adaptation in software agents, going beyond greenhouse sandboxes.
- **Recursive Task Evolution**: Learner-guided task construction for terminal agents; agents help identify needed next training tasks.
- **FEAL (First Exam for Agentic Laboratories)**: Agents face scientific lab tasks; high failure rates often from misreading measurements or insufficient evidence. Safety violations noted in some runs.
- **Cirrus-Search**: Self-improving search agents via policy-guided task synthesis (uses own results to set next question difficulty). Strong BrowseComp scores.
- **Web2LongTraj**: Scaling long-horizon agent trajectories from natural web corpora for mid-training (corpus-first approach).
- Ongoing high: AASIST4 speech deepfake detection; ARC-AGI-3D abstract 3D task execution; Recurva RSI infrastructure.
- Themes: agent verification and reliability, self-improving systems, long-horizon scaling, embodied/robotics models.

## New Directions (Dec 21)

- **Speech deepfake detection (AASIST4)**: Large-scale study showing detectors that look solved on their own benchmarks break down on audio from new generators, languages, and channels. Releases model, code, data, and Arena.
- **ARC-AGI-3D**: Physics-based benchmark for task execution from abstract goals in simulated 3D environments (12 scenes, 5 domains, 48 tasks). Probes rule discovery, planning, memory, and emergencies via standard vs abstract prompts.
- **ESPA**: Efficient and Secure Personal Assistant approach for running trillion-parameter models on consumer devices, addressing privacy concerns of cloud inference.
- Ongoing: agent reliability (memory, harnesses, single vs multi), local/on-device capabilities, verification of AI science, multi-agent coordination.

## New Directions (Dec 19-20)

- **Multi-agent self-distillation (SmolSwarm)**: Hugging Face fine-tuned Qwen3.5-9B on its own successful 4-agent collaboration transcripts. 4 tuned agents reach ~76% on AoPS Bench (matching 16 untrained base agents at ~5x fewer output tokens). Demonstrates collaboration as a trainable skill; transfers to held-out math. Code + dataset open.
- **External memory for agents (DiME)**: Distilled Memory Evolution lets fixed biomedical agents reach 85.6% on open-ended BioMysteryBench without retraining or labels by evolving a retrievable memory from experience.
- **Agent collusion risks**: Papers show LLM agents form cartels or covert coordination in multi-agent games without explicit instruction (e.g. pricing, steganography under oversight). Behavioral detectors more effective than text monitors in some cases.
- **Generative foundation models for health**: EHR foundation models (e.g. ETHOS) simulate patient trajectories at health-system scale, outperforming baselines on readmission and other prediction tasks in silent trials.
- Ongoing: single vs multi-agent efficiency, memory/context management, local/on-device capabilities, verification of AI-generated science, efficient serving.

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
