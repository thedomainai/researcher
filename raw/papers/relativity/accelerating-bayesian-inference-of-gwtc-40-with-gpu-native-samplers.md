---
title: "Accelerating Bayesian inference of GWTC-4.0 with GPU-native samplers"
authors: "Thomas C. K. Ng, Robin Chan, Thibeau Wouters, Metha Prathaban, Samson H. W. Leong"
year: 2026
citations: 0
paper_type: "primary"
domain: "relativity"
fetched: "2026-12-06T06:06:30.034371"
arxiv_id: "http://arxiv.org/abs/2612.06190v1"
source_api: "arxiv"
categories: "gr-qc, astro-ph.IM"
---

# Accelerating Bayesian inference of GWTC-4.0 with GPU-native samplers

**著者**: Thomas C. K. Ng, Robin Chan, Thibeau Wouters, Metha Prathaban, Samson H. W. Leong
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 相対性理論・重力

## Abstract

Next-generation gravitational-wave observatories will detect orders of magnitude more signals than current detectors. At this scale, parameter estimation with existing pipelines would become a bottleneck, as it takes hours to days per event. One way to speed up these analyses is GPU-native sampling, which takes advantage of massively parallel hardware. Several such samplers have been developed, but mostly tested on simulated signals or selected events rather than on a full catalogue of real events. We test four of these samplers in Jim on 150 binary-black-hole events from GWTC-4.0, using the full likelihood with the precessing, higher-multipole waveform model IMRPhenomXPHM. We compare their results and speed with reference analyses by the widely used CPU pipeline Bilby-dynesty. Among the four samplers, a parallelised version of the Bilby-dynesty nested sampler agrees with the reference on every event and is an order of magnitude faster, running on one H100 GPU instead of 24 CPU cores. At this speed, all 150 events can be analysed within a week on a single H100 GPU. We also identify what limits the speedup for GPU-native samplers and how future samplers could overcome it. These results show that GPU-native sampling has moved from proof of concept to a validated tool that can analyse a real catalogue considerably faster than the CPU pipeline. This makes it a promising route to parameter estimation for next-generation observatories.
