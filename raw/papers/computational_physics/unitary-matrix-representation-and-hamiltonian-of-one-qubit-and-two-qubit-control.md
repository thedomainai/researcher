---
title: "Unitary matrix representation and Hamiltonian of one-qubit and two-qubit control unitary gates in a quantum register"
authors: "Bibhas Adhikari, Aryan Jha"
year: 2026
citations: 0
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:08:52.961431"
doi: "https://doi.org/10.3389/frqst.2026.1881822"
openalex_id: "https://openalex.org/W7242485311"
source_api: "openalex"
---

# Unitary matrix representation and Hamiltonian of one-qubit and two-qubit control unitary gates in a quantum register

**著者**: Bibhas Adhikari, Aryan Jha
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 計算物理学

## Abstract

In this paper, we derive analytical expression of the parametrized unitary matrix U(θ) correspond to the canonical basis of n-qubit Hilbert space for any one-qubit and two-qubit controlled quantum gates in an n-qubit quantum register. Further, we derive a parametrized Hamiltonian (Hermitian matrix) H(θ) such that U(θ) = exp (−ιH(θ)), leading to a local Hamiltonian decomposition for quantum circuits composed of one-qubit and two-qubit controlled unitary gates. Consequently, we obtain cycle decomposition of permutation matrices of order 2n that correpond to CNOT gates and strings of X gates in the circuit. Finally, leveraging the obtained sparsity structure of U(θ), we numerically demonstrate that the GPU implementation for finding the output state U(θ) |ψ⟩for an n-qubit quantum state |ψ⟩outperforms both the CPU and GPU simulation runtimes of the widely adopted TensorCircuit simulator for n ≤ 22. However, for n > 22, the TensorCircuit GPU simulation shows a significant advantage in runtime performance.
