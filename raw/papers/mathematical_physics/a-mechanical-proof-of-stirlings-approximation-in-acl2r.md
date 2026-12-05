---
title: "A Mechanical Proof of Stirling's Approximation in ACL2(r)"
authors: "Ruben A. Gamboa"
year: 2026
citations: 1
paper_type: "primary"
domain: "mathematical_physics"
fetched: "2026-12-06T06:08:25.331043"
doi: "https://doi.org/10.4204/eptcs.459.1"
openalex_id: "https://openalex.org/W7242307202"
source_api: "openalex"
---

# A Mechanical Proof of Stirling's Approximation in ACL2(r)

**著者**: Ruben A. Gamboa
**年**: 2026 | **被引用数**: 1
**タイプ**: primary | **分野**: 数理物理学

## Abstract

Stirling's approximation to the factorial function is used extensively in science, appearing, for example, in thermal physics, where it is used to calculate entropy. It is also relevant to computer science, where it can be used to estimate the log of the factorial function, resulting in the familiar O(n ln n) bound for sorting. This paper describes a formalization in ACL2(r) of Stirling's approximation to the factorial function and its logarithm. Following the original mathematical derivation, the proofs proceed by first showing that Stirling's formula is correct up to a constant factor, then showing what the value of the constant must be. Along the way, an important equation due to Wallis is needed. This equation is especially significant to the ACL2 community, since its proof relies heavily on induction. The proof of Stirling's theorem and Wallis's formula also rely on the calculation of many integrals and the principle of integration by parts. As such, this formal proof serves both to validate ACL2(r)'s theory of integration, and to suggest some possible improvements.
