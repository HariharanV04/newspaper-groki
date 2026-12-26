# Research

Living document of notable papers, findings, and directions. Entries are refined over time; new work is added at the top of relevant sections.

**Last refined:** 2026-12-26

---

## New Directions (Dec 26)

- **RSIBench: Can AI Agents Improve Their Own Harnesses?** (top HF Daily Papers): Agents rewrite their own scaffolds (prompts, rules, tools, modules) while model weights stay frozen. Across seven frontier models and 100 tasks, all improved on unseen tasks (average +3.75 pp); Claude leading gains. Tests recursive self-improvement at the harness level.
- **3DGameAgentBench**: Evaluating coding agents under changing game requirements (multi-turn dialogue with additions, revisions, withdrawals of specs).
- **MoRA-World**: Hybrid neural simulator (frozen 33B MiniMax H3 video diffusion transformer + explicit 3D guidance) lifts mean real-robot success from 18% baseline to 66% on tabletop and mobile tasks. High sim-to-real correlation (r=0.980); fast rendering for live use.
- **LLaVA-OneVision-2.5**: Codec-native full-frame-rate streaming intelligence — reads compressed bitstream for changing regions to allocate visual budget efficiently (recorded + live video).
- Other notable: Looped weight-space programming (LLMs write transformer weights for algorithmic steps); shared cross-layer KV cache efficiency (2KB token ideas); continuous diffusion language models; robot-use agents across heterogeneous simulators (RUA-R1); dedicated memory writers; shelf life of LLM findings (many flaws expire or weaken over ~15 months).
- Themes: agent self-improvement of harnesses/scaffolds, sim-to-real robotics, long-context and streaming multimodal efficiency, weight-space and diffusion alternatives.

## New Directions (Dec 24)

- **WorkX: Privacy-first and Cost-efficient AI Assistant** (top HF Daily Papers): Desktop agents using local-cloud hybrid inference, shared context, and device optimizations to reduce cloud costs and latency while maintaining performance.
- **Nested-MoE**: Learning a family of models across memory budgets from a single pretrained MoE by nesting experts.
- **BeyondDRC**: Stress-testing LLM agents against human experts on analog IC layout (beyond basic DRC/LVS).
- **Learning What to Remember**: Dedicated memory writers for long-term AI agents to better extract and organize interaction history.
- **Situational context vs CoT**: Study showing ~95 words of context improved LLM decision quality more than chain-of-thought instructions (0.33 point gap).
- **AlienLab and other**: Benchmarks for AI agents discovering counterfactual scientific laws via experimentation; ongoing agent memory, world models, and specialized domain papers (genetics, robotics).
- GLM-5 technical report reinforces agentic engineering shift from vibe coding.

## New Directions (Dec 23)

- **Autonomous chip design tools (GPT-6.3-Astra agent)**: An LLM agent wrote its own C++ placement and routing tools for seven RISC-V designs (45nm/7nm) that beat both OpenROAD and a leading commercial flow on all five PPA metrics with zero DRC/DRV violations. Met setup timing in more cases and transferred to an unseen design with speedup. First demonstration of this kind reported.
- **Datum-4B robotics efficiency**: Open 4B model (fine-tuned on scripted simulator demonstrations) matched a 27B RL baseline on LIBERO at roughly 1/880 the estimated training compute. Online RL further boosted multi-stage tasks; zero-shot transfer completed 15/20 real-arm pick-and-place trials.
- **Proposer-composer harness (PCH) on constrained math**: Two-model pipeline lifted OLMo-2-32B from 4.5% to 61.7% on Omega under method/length/character bans. Models re-apply banned methods under new names; auxiliary feedback is not free lunch in agentic discovery.
- Other recent: post-training loops improve hybrid/looped transformers on math/science/code; recursive self-improvement and multi-agent scientific co-design; feedback costs in agentic algorithm discovery.
- Themes continue: agent autonomy in specialized domains (EDA, robotics), harness design for reliability, efficient training, self-improvement limits.

## New Directions (Dec 22)

- **Agent harness verification (vHarness)**: First formalization of a real agent harness (e.g. DeepSeek-style) via microkernel architecture for verification.
- **TwinEnv-Bench**: Counterfactual evaluation of reactive and proactive environment adaptation in software agents, going beyond greenhouse sandboxes.
- **Recursive Task Evolution**: Learner-guided task construction for terminal agents; agents help identify needed next training tasks.
- **FEAL (First Exam for Agentic Laboratories)**: Agents face scientific lab tasks; high failure rates often from misreading measurements or insufficient evidence. Safety violations noted in some runs.
- **Cirrus-Search**: Self-improving search agents via policy-guided task synthesis (uses own results to set next question difficulty). Strong BrowseComp scores.
- **Web2LongTraj**: Scaling long-horizon agent trajectories from natural web corpora for mid-training (corpus-first approach).
- Ongoing high: AASIST4 speech deepfake detection; ARC-AGI-3D abstract 3D task execution; Recurva RSI infrastructure.
- Themes: agent verification and reliability, self-improving systems, long-horizon scaling, embodied/robotics models.

[Prior sections retained below for continuity.]
