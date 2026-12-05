---
title: "Reanchoring Quantum Monte Carlo with Tensor-Train Sketching"
authors: "Ziang Yu, Shiwei Zhang, Yuehaw Khoo"
year: 2026
citations: 7
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:08:45.420152"
doi: "https://doi.org/10.1137/26m1848710"
openalex_id: "https://openalex.org/W4404391991"
source_api: "openalex"
---

# Reanchoring Quantum Monte Carlo with Tensor-Train Sketching

**著者**: Ziang Yu, Shiwei Zhang, Yuehaw Khoo
**年**: 2026 | **被引用数**: 7
**タイプ**: primary | **分野**: 計算物理学

## Abstract

We propose a novel algorithm for calculating the ground-state energy of quantum many-body systems by combining auxiliary-field quantum Monte Carlo (AFQMC) with tensor-train sketching. In AFQMC, a good trial wavefunction to guide the random walk is crucial for improving the sampling efficiency and controlling the sign problem. Our proposed method iterates between determining a new trial wavefunction in the form of a tensor train, derived from the current walkers, and using this updated trial wavefunction to anchor the next phase of AFQMC. Numerical results demonstrate that the algorithm is highly accurate for large spin systems. The overlap between the estimated trial wavefunction and the ground-state wavefunction also achieves high fidelity. We additionally provide a convergence analysis, highlighting how an effective trial wavefunction can reduce the variance in the AFQMC energy estimation. From a complementary perspective, our algorithm also extends the reach of tensor-train methods for studying quantum many-body systems.
