# Trends

High-level themes. Updated when the landscape shifts; not a daily dump.

**Last refined:** 2026-12-09

---

## Dominant Themes (mid-Dec 2026)

1. **Edge and physical AI decision models closing the perception-action loop**  
   OmAI VLX-Decide demonstrates practical edge-native multimodal decision-making with sub-100ms latency and open weights, topping specialized benchmarks. Complements Spirit v1.8 data-efficient robotics foundations. Physical AI open models expanding beyond pure perception.

2. **NVIDIA open research leadership at NeurIPS**  
   Nemotron-Cascade Best Paper shows sequential domain-wise RL produces strong small reasoning models that outperform much larger teachers on coding. Sigma introduces continuous diffusion parallel generation. Open climate (STRATA) and robotics (Alpamayo) tools reinforce NVIDIA’s open model push.

3. **Efficient long-context multimodal MoEs dominating open uptake**  
   Qwen4-35B-A3B (35B/~3B active, 1M context, multimodal, Apache 2.0) leads HF trending (still #1 on Dec 9) with rapid FP8/GGUF/local support. Continues Chinese labs’ strength in high-capability open weights that are practical for local and low-cost deployment. Amazon Ergo as largest US open-weight alternative.

4. **Open scientific embeddings and full openness**  
   Ai2 SPECTER3 family improves on prior scientific embeddings with full open release. Continues Ai2’s Beyond the Model emphasis on weights + evaluation + reproducibility.

5. **Agent harness minimalism and limits of full automation**  
   Freehand shows minimal harnesses can beat first-party tools at lower cost on frontier models. Meta Mini-Frontier-Lab shows agents still struggle to fully automate open-ended LLM training (low expert-bar success rates).

6. **Stable free/low-cost compute alongside local stacks**  
   Kaggle ~30h/week remains primary free GPU quota. HF ZeroGPU (Blackwell), Modal $30/mo, Colab, Lightning, NIM, Groq, OpenRouter free tiers continue. Local inference (llama.cpp, Unsloth GGUFs, MLX) critical for privacy, cost, and edge (Qwen4, Spirit, VLX-Decide).

## Dominant Themes (early-mid Dec 2026)

1. **Novel non-autoregressive generation (language flow matching)**  
   Black Forest Labs FLUNG 8B demonstrates scalable training of language flow models from scratch on 1T tokens. Parallel block refinement (128 tokens) retains quality better under aggressive parallel decoding than discrete diffusion at matched scale; distillable for large speedups. Positions flow matching as a viable alternative path beyond pure autoregressive and discrete diffusion. Discussion continuing as of Dec 7.

2. **Extreme compression for edge physical AI and robotics**  
   Multiverse Computing Ash applies CompactifAI to π0.5, reducing to ~1.5B params that fit and run offline on 8GB Jetson Orin Nano Super with competitive or better simulation benchmark scores. Highlights practical path from large open VLAs to deployable edge robot control without cloud dependency.

3. **Efficient long-context multimodal MoEs dominating open uptake**  
   Qwen4-35B-A3B (35B/~3B active, 1M context, multimodal, Apache 2.0) leads HF trending (still #1 on Dec 7) with rapid FP8/GGUF/local support. Continues Chinese labs’ strength in high-capability open weights that are practical for local and low-cost deployment.

4. **Open scientific and biological foundation models + deep research agents**  
   NASA BridgeRNA (~45M params) for gene expression (spaceflight + public data) shows strong masked reconstruction and utility for astronaut health/cancer research. Complements MedGemma 2, CellGemma, and Ai2 DR Tulu 2 (4B SOTA open deep-research agent trained cheaply in simulation).

5. **Full openness and day-0 inference maturity**  
   Ai2 Beyond the Model series (Molmo 3 with 3D, DR Tulu 2, Olmicro) emphasizes weights + data + code. Strong Transformers/llama.cpp/Ollama/Unsloth support for new open models enables immediate local experimentation. v5.26.0 native Qwen4 + Molmo 3.

6. **Agent harness minimalism and simulation for efficiency**  
   Freehand shows minimal harnesses can beat first-party tools at lower cost on frontier models. DR-Anything enables cheap scalable RL for research agents via local simulation (no sim-to-real gap). PocketRL lowers barriers for verifiable-reward RL.

7. **Stable free/low-cost compute alongside local stacks**  
   Kaggle ~30h/week remains primary free GPU quota. HF ZeroGPU (Blackwell), Modal $30/mo, Colab, Lightning, NIM, Groq, OpenRouter free tiers continue. Local inference (llama.cpp, Unsloth GGUFs, MLX) critical for privacy, cost, and edge (Ash, Qwen4, Molmo 3).

## Dominant Themes (early Dec 2026)

1. **Full openness for small-scale research models**  
   Ai2 Olmicro: five hybrid base models (275M–2.7B, 80% Gated DeltaNet + 20% attention, 64K context) released with training data, code, and 1,707 intermediate checkpoints. Matches larger peers on base evals with fewer tokens; enables controlled study of modern architectures at modest compute. Continues trend of transparent research releases (cf. Apertus, Pythia successors).

2. **Open models closing the proprietary gap at low cost**  
   HF Fall 2026 State of Open Source: open models trail frontier by only months at ~1/10 cost. Chinese labs (Qwen, Kimi, DeepSeek) dominate most-liked open releases; coding/agents nearly match proprietary while science lags. Inkling Mini and Ternary Bonsai exemplify practical local capability.

3. **Loop Transformer and hybrid recurrent architectures for efficiency**  
   Continued dominance of looped/hybrid designs (Inkling Mini still high trending, GLM-5.4, Olmicro Gated DeltaNet hybrids). Shared-weight or recurrent layers increase effective depth with controlled memory.

4. **Local and edge-capable open multimodal models**  
   Inkling 2 Mini (~26B/3B active looped MoE, Apache 2.0) and Ternary-Bonsai (~6GB) remain practical on consumer hardware. Heavy GGUF activity; quantization routes expanding. Now joined by Qwen4-35B-A3B and edge robotics Ash.

5. **Agent context management, co-evolution limits, and efficiency**  
   NVIDIA model-driven context API gains; CoEvoBench recursion walls; low ROI of parallel subagents. Research focus on harness design and self-management.

6. **Stable free/low-cost compute alongside local stacks**  
   Kaggle ~30h/week remains primary free GPU quota. Modal, ZeroGPU, Cloudflare, E2B, Lightning, NIM, Groq, OpenRouter free tiers continue. Local inference (llama.cpp, Unsloth, MLX) key for privacy/cost. Olmicro suitable for modest GPU research.

*Note: Full historical theme entries remain below. Older themes are retained for continuity. See git history for complete prior content.*
