---
title: "Quantum Hardware Measurement Experiments for the Lattice Boltzmann Method"
authors: "Melvina Quartey, Oskari Kerppo, Ossi Niemimäki, William Steadman, Lucy T. Zhang"
year: 2026
citations: 0
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:08:58.959271"
arxiv_id: "http://arxiv.org/abs/2612.05814v1"
source_api: "arxiv"
categories: "quant-ph, physics.comp-ph"
---

# Quantum Hardware Measurement Experiments for the Lattice Boltzmann Method

**著者**: Melvina Quartey, Oskari Kerppo, Ossi Niemimäki, William Steadman, Lucy T. Zhang
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 計算物理学

## Abstract

Quantum algorithms for computational fluid dynamics can encode a lattice field in a number of qubits logarithmic in the number of sites, but reading out the full field requires a number of measurements that grows exponentially with the size of the register. We avoid this bottleneck by measuring a global observable, the acoustic energy, which in the quantum one-step simplified lattice Boltzmann method (QOSSLBM) is diagonal in the computational basis and can be estimated from post-selected shots. We derive the shot-noise variance of the estimator, implement multistep evolution with dynamic circuits, and run the pipeline on noiseless simulators and on IBM Heron processor, IQM Emerald, and Quantinuum System Model H2 hardware for two-dimensional lattices of up to $64\times64$ sites. In the absence of hardware noise, the variance model predicts the spread of the estimate to $0.3\%$. For a single-site initial pulse, the shot cost is independent of lattice size, while the two-qubit gate count grows only logarithmically with the number of sites. On hardware, every noisy backend underestimates the energy, in the direction of the fully depolarized state. The bias ranges from $-1.4\%$ on the smallest lattice to $-33\%$ at the larger lattices across trapped-ion and superconducting processors. Dynamic circuits advance the state, and we demonstrate this for up to three time steps, but post-selection significantly raises the shots needed for a fixed accuracy between one and three steps.
