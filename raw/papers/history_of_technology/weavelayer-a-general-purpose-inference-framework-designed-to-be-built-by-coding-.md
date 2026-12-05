---
title: "WeaveLayer: A General-Purpose Inference Framework Designed to Be Built by Coding Agents"
authors: "Weiliang Liu"
year: 2026
citations: 0
paper_type: "primary"
domain: "history_of_technology"
fetched: "2026-12-06T06:03:11.522600"
doi: "https://doi.org/10.48550/arxiv.2612.03253"
openalex_id: "https://openalex.org/W7242346181"
source_api: "openalex"
---

# WeaveLayer: A General-Purpose Inference Framework Designed to Be Built by Coding Agents

**著者**: Weiliang Liu
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 技術史

## Abstract

Traditional inference frameworks put a human reviewer on every change; existing purely agent-driven systems build a serving stack for one deployment at a time. WeaveLayer takes a path between the two: it is a general-purpose inference framework that one engineer develops by directing coding agents. It is not limited to one type of model: it serves LLM, vision-language, speech and video models, among others. No human routinely reviews its changes line by line, yet the engineer stays deeply involved, owning direction, architecture and code taste, and reviewing the modules they care about; agents write, independently review, debug and continuously refactor the code. Its development rules go with human nature instead of against it: code expands and then contracts, and users get fewer guarantees and are asked for more. In addition, testing is optimized as the new bottleneck, and inference know-how is distilled into skills tested by blind replay. The framework design serves this method: AI acts as the compiler and code is the IR; Ops are self-contained, the runtime is model-agnostic, and a model is just a weave of layers (Ops), so most work on a model stays in its own code. On DeepSeek-V4.1-Flash under InferenceX AgentX on GB300, two months after the model's release, WeaveLayer leads the official vLLM and SGLang results at equal interactivity: by a median of 144% and 70% in throughput per GPU in aggregated serving, and by 15% and 21% in disaggregated serving. With aggregated configurations of its own, WeaveLayer further extends the highest throughput by 80% and the highest interactivity by 21% beyond the best aggregated vLLM or SGLang result, at matched precision under the benchmark's rules.
