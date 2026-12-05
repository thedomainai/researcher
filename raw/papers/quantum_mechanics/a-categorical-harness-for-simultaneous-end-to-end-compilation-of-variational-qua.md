---
title: "A categorical harness for simultaneous end-to-end compilation of variational quantum programs"
authors: "Ximo Wang, Xi Zhao, Rui Li, Shikun Zhang, Zheng Qin"
year: 2026
citations: 0
paper_type: "primary"
domain: "quantum_mechanics"
fetched: "2026-12-06T06:06:12.806830"
arxiv_id: "http://arxiv.org/abs/2612.03441v1"
source_api: "arxiv"
categories: "quant-ph"
---

# A categorical harness for simultaneous end-to-end compilation of variational quantum programs

**著者**: Ximo Wang, Xi Zhao, Rui Li, Shikun Zhang, Zheng Qin
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 量子力学・量子情報

## Abstract

Realizing large-scale fault-tolerant quantum computing hinges on quantum compilers to map abstract algorithms onto native physical hardware, yet existing compilation pipelines suffer from prohibitive compilation overheads, intricate hardware operations and degraded output fidelity, severely limiting their scalability. Choices made during gate decomposition and placement determine the routes and schedules available downstream. We represent a compiled program as a composition of maps between typed quantum-classical interfaces. Our categorical harness optimizes the composition against the task requirements and the physical cost of the complete program. Given a task specification and a realizable hardware platform, the harness rewrites the diagram, verifies the observables specified by the task and uses physical cost bounds to certify optimal end-to-end strategies. Across eleven neutral-atom pipelines, encoded quantum-memory and Steane benchmarks, nine variational applications and superconducting hardware, the harness improves on the corresponding host workflows, reducing native operation counts, depth, physical qubit occupancy and execution time while improving fidelity, logical readout accuracy and task acceptance. In four paired blocks on Haituo, the gate-minimum strategy used one-seventh as many native gates per shot as LightCone and reduced mean absolute energy error by 75.1%. Together, these results establish categorical diagram rewriting as a rigorous foundation for scalable, resource-efficient quantum compilation across near-term and fault-tolerant architectures.
