# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2026-12-27

---

## New Directions (Dec 27)

- **RSIBench: Can AI Agents Improve Their Own Harnesses?** (top HF Daily Papers, 181+ upvotes): Agents rewrite their own scaffolds (prompts, rules, tools, modules) while model weights stay frozen. Across models and tasks, average positive gains on unseen tasks; Claude leading. Tests recursive self-improvement at the harness level.
- **DeepMind MultiVerse**: Tool-use benchmark simulating 35 everyday services (809 tools in sandbox). Best combination (GPT-6 Astra + OpenHands) ~70% success; strongest open (Kimi K3) ~52%. Key failure mode: agents often finish without asking the simulated user for private information, collapsing success rates.
- **CMU FlashCUA**: Open Apache-2.0 serving stack turns off-the-shelf VLMs into real-time computer-use agents (~100 ms screenshot-to-action). Qwen4-35B-A3B on single B300 ~100 ms/turn; faster than some closed systems on Aim Trainer.
- **OpenMOSS ETA-RL-27B / OpenETA-RL**: Demonstration-free simulation RLVR for robot agents. Lifts base from low teens to ~79% across broad multi-simulator tasks; strong OOD and reported zero-shot real-robot transfer. Hybrid architecture + Clean MCP control.
- **3DGameAgentBench**: Evaluating coding agents under changing game requirements (multi-turn dialogue with additions, revisions, withdrawals).
- **LLaVA-OneVision-2.5**: Codec-native full-frame-rate streaming intelligence — reads compressed bitstream for changing regions to allocate visual budget efficiently (recorded + live video).
- Other notable: ReSink (recurrent state vs attention sinks in hybrid LLMs); shared cross-layer KV cache efficiency; ongoing agent self-improvement, sim-to-real, long-context efficiency.
- Themes: agent self-improvement of harnesses/scaffolds, embodied RL without demos, real-time computer-use, streaming multimodal, Japanese/open research models.

## New Directions (Dec 26)

- **RSIBench: Can AI Agents Improve Their Own Harnesses?** (top HF Daily Papers): Agents rewrite their own scaffolds (prompts, rules, tools, modules) while model weights stay frozen. Across seven frontier models and 100 tasks, all improved on unseen tasks (average +3.75 pp); Claude leading gains. Tests recursive self-improvement at the harness level.
- **3DGameAgentBench**: Evaluating coding agents under changing game requirements (multi-turn dialogue with additions, revisions, withdrawals of specs).
- **MoRA-World**: Hybrid neural simulator (frozen 33B MiniMax H3 video diffusion transformer + explicit 3D guidance) lifts mean real-robot success from 18% baseline to 66% on tabletop and mobile tasks. High sim-to-real correlation (r=0.980); fast rendering for live use.
- **LLaVA-OneVision-2.5**: Codec-native full-frame-rate streaming intelligence — reads compressed bitstream for changing regions to allocate visual budget efficiently (recorded + live video).
- Other notable: Looped weight-space programming (LLMs write transformer weights for algorithmic steps); shared cross-layer KV cache efficiency (2KB token ideas); continuous diffusion language models; robot-use agents across heterogeneous simulators (RUA-R1); dedicated memory writers; shelf life of LLM findings (many flaws expire or weaken over ~15 months).
- Themes: agent self-improvement of harnesses/scaffolds, sim-to-real robotics, long-context and streaming multimodal efficiency, weight-space and diffusion alternatives.

[Prior sections from Dec 24 and earlier retained below for continuity.]
