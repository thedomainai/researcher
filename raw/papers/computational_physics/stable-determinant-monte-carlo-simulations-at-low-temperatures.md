---
title: "Stable determinant Monte Carlo simulations at low temperatures"
authors: "Thomas Luu, Johann Ostmeyer, Petar Sinilkov, Finn L. Temmen"
year: 2026
citations: 2
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:08:45.432827"
doi: "https://doi.org/10.1103/52s8-n486"
openalex_id: "https://openalex.org/W7148509778"
source_api: "openalex"
---

# Stable determinant Monte Carlo simulations at low temperatures

**著者**: Thomas Luu, Johann Ostmeyer, Petar Sinilkov, Finn L. Temmen
**年**: 2026 | **被引用数**: 2
**タイプ**: primary | **分野**: 計算物理学

## Abstract

At low temperatures T where $\nicefrac{1}{T}=\beta\gg1$ the na"ive implementation of determinant quantum Monte Carlo (DQMC) methods suffers from loss of precision and numerical instabilities when evaluating the fermion determinant. In double precision the simulations of systems with a band width Δ deteriorate around β Δ ≈ 70 . This instability propagates into the calculation of observables that rely on the evaluation of the inverse of the fermion matrix, or the Green’s function. For DQMC methods that rely on the Hamiltonian Monte Carlo (HMC) algorithm, an additional complication comes from evaluating the force terms required for integrating Hamilton’s equations of motion, since here loss of precision and numerical instabilities are also prevalent. We show how to address all these issues using various choices of matrix decompositions, allowing us to simulate at β ≳ 100 or β Δ ≳ 600 , which corresponds to room temperature for graphene structures. Furthermore, our implementation has numerical costs that scale similarly to the na"ive implementation, namely as 𝒪 ( N x 3 N t ) , where N x ( N t ) is the number of spatial (temporal) sites.
