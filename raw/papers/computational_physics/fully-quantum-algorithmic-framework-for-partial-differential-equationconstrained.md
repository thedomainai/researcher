---
title: "Fully quantum algorithmic framework for partial differential equation–constrained optimization"
authors: "Yuki Sato, Jumpei Kato, Hiroshi Yano, Kosuke Ito, Naoki Yamamoto"
year: 2026
citations: 6
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:08:52.964073"
doi: "https://doi.org/10.1103/rv6r-hm7k"
openalex_id: "https://openalex.org/W7106161129"
source_api: "openalex"
---

# Fully quantum algorithmic framework for partial differential equation–constrained optimization

**著者**: Yuki Sato, Jumpei Kato, Hiroshi Yano, Kosuke Ito, Naoki Yamamoto
**年**: 2026 | **被引用数**: 6
**タイプ**: primary | **分野**: 計算物理学

## Abstract

Partial differential equation (PDE)-constrained optimization, where an optimization problem is subject to PDE constraints, arises in various applications such as design, control, and inference. Solving such problems is computationally demanding because it requires repeatedly solving a PDE and using its solution within an optimization process. In this paper, we first propose a fully quantum algorithmic framework for solving PDE-constrained optimization problems. The proposed method combines a quantum PDE solver that prepares the solution vector as a quantum state, and a quantum optimizer that assumes oracle access to a quantized objective function. The central idea is the explicit construction of the oracle in a form of block-encoding for the objective function, which coherently uses the output of a quantum PDE solver. This enables us to avoid classical access to the full solution that requires quantum state tomography canceling out the potential quantum speedups. We also derive the overall computational complexity of the proposed method with respect to parameters for optimization and PDE simulation, where quantum speedup is inherited from the underlying quantum PDE solver. We numerically demonstrate the validity of the proposed method by applications, including a parameter calibration problem in the Black-Scholes equation and a material parameter design problem in the wave equation. This work presents the concept of composing quantum subroutines so that the weakness of one (i.e., prohibitive readout overhead) is neutralized by the strength of another (i.e., coherent oracle access), toward a bottleneck-free quantum algorithm.
