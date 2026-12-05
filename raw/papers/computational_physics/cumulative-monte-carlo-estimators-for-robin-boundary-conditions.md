---
title: "Cumulative Monte Carlo estimators for Robin boundary conditions"
authors: "Louis d'Alençon, Daniel Yaacoub, Mégane Bati, Stéphane Blanco, Mathis Boiteau"
year: 2026
citations: 0
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:09:03.788656"
arxiv_id: "http://arxiv.org/abs/2612.03480v1"
source_api: "arxiv"
categories: "cond-mat.stat-mech, math.NA, physics.comp-ph"
---

# Cumulative Monte Carlo estimators for Robin boundary conditions

**著者**: Louis d'Alençon, Daniel Yaacoub, Mégane Bati, Stéphane Blanco, Mathis Boiteau
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 計算物理学

## Abstract

Diffusion problems with Robin boundary conditions admit two equivalent Feynman--Kac formulations: a stopping-time representation based on a killed reflected Brownian motion and a multiplicative representation based on a boundary-local-time survival functional. Although equivalent at the level of the physical observable, these formulations lead to different Monte Carlo strategies, particularly in the regime of weak boundary absorption, where explicit sampling of the termination event can become computationally costly. In this work, two cumulative Monte Carlo estimators are developed from the multiplicative formulation, exploiting the successive contributions carried by the boundary-interaction history. Their construction relies on a probabilistic-jump representation of the semi-reflected Brownian motion. We establish that their relative variance decreases linearly with the boundary absorption probability. Furthermore, the truncation error associated with the underlying infinite-series representation can be controlled with a logarithmic complexity. As a result, for a prescribed statistical accuracy, the computational cost of the method remains uniformly bounded, in contrast with standard estimators whose cost diverges in the weak absorption probability limit. These results highlight the computational advantages of cumulative estimators based on the multiplicative formulation and establish their efficiency in treating diffusion problems with Robin boundary conditions.
