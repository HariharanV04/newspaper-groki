# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2027-01-02

---

## New Directions (Jan 2 / Jan 1)

- **ABForge** (arXiv 2612.49973, HF Papers): Post-training (SFT + GRPO) of Qwen-3-8B for paper-grounded ablation design. Two tasks — Ablation Objective Identification and Ablation Experiment Synthesis — with audit-in-the-loop CoT synthesis that recovers omitted baselines/protocols. ABForge-8B shows large gains on Ablation-Eval and beats prior larger open models. Models and data released.
- **DreamOne** (arXiv 2612.51192): Video-only test-time self-improvement for unified world-action models. Model generates candidate future videos for unseen robot tasks, self-filters successful trajectories via video understanding, and fine-tunes on the selected videos (no new action labels or physical interactions). Substantial reported gains on unseen tasks in simulation (LIBERO) and real-world Franka manipulation.
- Other recent: MatDuet (agentic procedural material extraction from generative video), HiBlock (hierarchical block-size policy for diffusion LLMs), various agent evaluation and self-improvement works.
- Themes: automated scientific reasoning and experiment design grounded in papers, video-only / imagination-based self-improvement for robotics and world models, continued focus on looped/sparse efficiency and agent systems.

[Prior sections from Jan 1 and earlier retained below for continuity.]

## New Directions (Jan 1 / Dec 31)

- **HF Daily Papers leaders / highly voted**: WoRV-0 (compact 9B VLM trained in simulation for native robot control with memory and reasoning; high zero-shot success on RoboMME via Adaptive Keypose); Omni Agents' Last Exam (professional audio-visual agent workflows across domains); Reelvolve (recursively self-evolving code-video agents); Dory2.0 4B (NVIDIA looped LM improving with loop count via shared recurrent block); VisionCoder (physical understanding by reconstructing world as executable code; transfers to 3D, spatial QA, robotics); SkyCUA (real-time computer-use at 27B with low latency).
- Themes: agent self-evolution and recursive improvement, sim-to-real robotics with memory/reasoning, looped and self-speculative architectures for efficiency, physical world understanding via code, verifiable and cost-aware agent systems.

[Prior sections from Dec 31 and earlier retained below for continuity.]
