---
title: "Physics-Informed Learning for Orbital Uncertainty Propagation with Error Bounds"
authors: "Chun-Wei Kong, Morteza Lahijanian, Jay McMahon"
year: 2026
citations: 0
paper_type: "primary"
domain: "mathematical_physics"
fetched: "2026-12-06T06:08:25.341359"
doi: "https://doi.org/10.2514/1.g010034"
openalex_id: "https://openalex.org/W7207583480"
source_api: "openalex"
---

# Physics-Informed Learning for Orbital Uncertainty Propagation with Error Bounds

**著者**: Chun-Wei Kong, Morteza Lahijanian, Jay McMahon
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 数理物理学

## Abstract

The Fokker–Planck partial differential equation (FP-PDE) governs uncertainty evolution in stochastic dynamic systems. In orbital dynamics, solving the FP-PDE is challenging because of nonlinear motion, high-dimensional states, and large space–time domains. A physics-informed neural network (PINN) approach is developed to approximate the FP-PDE solution as a single space–time probability density while also quantifying its worst-case approximation error. In principle, this approach is independent of the choice of state coordinates and neural network architecture. Specifically, to enforce probability density function (PDF) properties into the neural network, a physics-informed neural network with a Gaussian mixture model (PINN-GMM) is designed. A companion error PINN learns the dynamics of the approximation error and yields time-dependent bounds that define an ambiguity set of PDFs. This ambiguity set enables rigorous computation of upper and lower bounds on event probabilities through tractable linear programs. Numerical studies on illustrative one-dimensional examples and several four-dimensional to six-dimensional orbital test cases demonstrate accurate uncertainty propagation, correct and informative error bounds, and improved reliability over common uncertainty-propagation baseline methods (Gaussian approximation, unscented transform, and Gaussian mixture model). Constructing the PINN-GMM requires offline training, making it costlier than the baseline approximations. Once trained, however, a single forward pass returns the density at any time in submillisecond time (0.16 ms in the proposed implementation).
