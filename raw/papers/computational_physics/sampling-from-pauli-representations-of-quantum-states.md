---
title: "Sampling from Pauli Representations of Quantum States"
authors: "Michele Minervini, Josh Goldman, Mark M. Wilde, Zoë Holmes, Manuel S. Rudolph"
year: 2026
citations: 0
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:08:58.958936"
arxiv_id: "http://arxiv.org/abs/2612.06260v1"
source_api: "arxiv"
categories: "quant-ph, physics.comp-ph"
---

# Sampling from Pauli Representations of Quantum States

**著者**: Michele Minervini, Josh Goldman, Mark M. Wilde, Zoë Holmes, Manuel S. Rudolph
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 計算物理学

## Abstract

Sampling the results of quantum-mechanical experiments comes naturally to quantum computers and is believed to be hard for classical computers, making it a popular route toward quantum advantage. This raises the question of when a simplified classical representation of the quantum state can still produce accurate samples. Here we present an autoregressive algorithm that samples from the Pauli expectation values of a quantum state, with locally normalized probabilities that remain valid for approximate states. In particular, we prove that accurate representations of reduced states yield globally accurate samples, without needing a globally accurate state, whenever the conditional mutual information (CMI) between measurement outcomes decays quickly. Using Patchwork Pauli Propagation to evolve such reduced states, we simulate and sample quantum states from three prominent works. First, we sample from warm-started QAOA circuits of depth 6 on random 3-regular graphs with up to 100000 qubits. Second, on near-symmetric Max-SAT problems proposed for an exponential speedup with one-layer QAOA, we find the planted solution in a time linear in the number of gates and with asymptotically a constant factor more samples than the noiseless QAOA. Finally, we simulate a recent sample-based Krylov quantum diagonalization experiment, generating millions of samples per second and reaching the exact ground-state energy with fewer samples than the quantum device.
