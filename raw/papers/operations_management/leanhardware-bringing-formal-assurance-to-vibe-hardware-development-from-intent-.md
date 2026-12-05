---
title: "LeanHardware: Bringing Formal Assurance to Vibe Hardware Development from Intent to RTL via Lean 4"
authors: "Wenji Fang, Ziyi Yang, Peichen Xie, Xian Zhang, Ruize Tang"
year: 2026
citations: 0
paper_type: "primary"
domain: "operations_management"
fetched: "2026-12-06T06:05:04.842894"
doi: "https://doi.org/10.48550/arxiv.2612.05355"
openalex_id: "https://openalex.org/W7242543115"
source_api: "openalex"
---

# LeanHardware: Bringing Formal Assurance to Vibe Hardware Development from Intent to RTL via Lean 4

**著者**: Wenji Fang, Ziyi Yang, Peichen Xie, Xian Zhang, Ruize Tang
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: オペレーション管理

## Abstract

As LLMs become increasingly capable of generating RTL, ensuring that AI-generated hardware faithfully implements designer intent remains a fundamental challenge. This requires addressing two correctness gaps: natural-language specifications may not accurately capture intended behavior, and generated RTL may not satisfy the resulting specifications. To address these challenges, we present LeanHardware, a formal-methods-based framework that brings end-to-end assurance to vibe hardware development from designer intent to RTL in two stages. In Stage 1, LeanHardware uses executable LeanSpec models to identify specification uncertainties through concrete execution and clarify intended behavior through designer feedback. In Stage 2, LeanHardware directly generates Verilog, translates it into LeanRTL using a deterministic parser, and constructs Lean-checked refinement proofs against the clarified LeanSpec reference models. Across 329 designs from four benchmarks, LeanHardware achieves 98%, 98%, 94%, and 91% functional correctness on VerilogEval, RTLLM, CVDP, and ChipBench, respectively. With the same backbone LLM, Stage 1 improves RTL correctness from 81.5% to 96.0% on corrected benchmarks, while Stage 2 establishes unbounded refinement proofs for 79.0% and 92.1% of designs against cycle-level and transaction-level specifications, respectively. Our results show that proof-guided correction further improves weaker LLMs, while for stronger LLMs, specification clarification drives most correctness gains and formal proving primarily provides certification.
