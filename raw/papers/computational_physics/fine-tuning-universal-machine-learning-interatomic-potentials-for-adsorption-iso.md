---
title: "Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms"
authors: "Nancy Semwal, Utkarsh Bhardwaj, Manoj Warrier"
year: 2026
citations: 0
paper_type: "primary"
domain: "computational_physics"
fetched: "2026-12-06T06:09:03.787330"
arxiv_id: "http://arxiv.org/abs/2612.05566v1"
source_api: "arxiv"
categories: "cond-mat.mtrl-sci, physics.chem-ph, physics.comp-ph"
---

# Fine-tuning universal machine-learning interatomic potentials for adsorption isotherms

**著者**: Nancy Semwal, Utkarsh Bhardwaj, Manoj Warrier
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 計算物理学

## Abstract

Metal-organic frameworks (MOFs) offer chemically tuneable pores for gas adsorption, and Mg-MOF-74 stands out for one of the highest room-temperature CO$_2$ uptakes in the literature. Grand-canonical Monte Carlo simulations are an established method for obtaining adsorption properties of MOFs and recently, machine-learning interatomic potentials (MLIPs) have been aiming to bring first-principles energetics to these simulations at a fraction of the cost. Universal MLIPs are trained on broad, diverse chemistry and their pretrained weights already encode transferable physics, but none is specialised to a given system. Fine-tuning pretrained models is a proven machine learning practice for improving accuracy in a specific domain with less data and compute when compared with training from scratch. In this work, we fine-tune the foundational models UMA-S and UMA-M on a Density Functional Theory (DFT) dataset for CO$_2$ in Mg-MOF-74 and evaluate their energies, forces and adsorption predictions. Fine-tuning substantially reduces interaction-energy and adsorbate-force errors for both models, improves agreement with experimental uptake, and brings the predicted heat of adsorption closer to experiment. Both models capture Mg-MOF-74's signature open metal sites which are the driver behind its exemplary low-pressure uptake. To assess the amount of reference data needed to achieve these improvements, we fine-tune UMA-S on nested subsets of different sizes spanning a range of CO$_2$ loadings. These subsets recover much of the improvement in adsorption predictions using fewer trajectories than the full dataset. The proposed methodology once again demonstrates the efficacy of targeted fine tuning and can be extended to more such host-guest pairs.
