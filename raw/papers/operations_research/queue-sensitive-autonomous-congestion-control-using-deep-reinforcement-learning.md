---
title: "Queue-sensitive autonomous congestion control using deep reinforcement learning"
authors: "Omoruyi Osemwegie, Moses Opaleye, Jane Nkwor, Kennedy Okokpujie"
year: 2026
citations: 0
paper_type: "primary"
domain: "operations_research"
fetched: "2026-12-02T06:06:12.382181"
doi: "https://doi.org/10.11591/ijai.v15.i6.pp5159-5175"
openalex_id: "https://openalex.org/W7240544364"
source_api: "openalex"
---

# Queue-sensitive autonomous congestion control using deep reinforcement learning

**著者**: Omoruyi Osemwegie, Moses Opaleye, Jane Nkwor, Kennedy Okokpujie
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: オペレーションズリサーチ

## Abstract

Bufferbloat mitigation at modern bottleneck routers is essential for maintaining low queuing delay without sacrificing link utilization. However, the manual parameter tuning requirements of random early detection (RED) remain a significant barrier to deployment. This paper investigates how three value-based deep reinforcement learning (DRL) algorithms, deep Q-network (DQN), double-deep Q-network (DDQN), and double-deep Q-network with prioritized experience replay (DDQN-PER), can autonomously optimizing RED's queue weight parameter (w_q) in latency-sensitive network using network simulator 3 (ns-3). Through systematic zero-shot evaluation under out-of-distribution (OOD) conditions with 10× increase in bottleneck severity, DDQN-PER achieves 32% lower queuing delay than controlled delay (CoDel) at twice the maximum training load, with near-perfect flow fairness (Jain's index 0.997) and full link utilization, without retraining. A universal fairness collapse observed at three times the maximum training load across all algorithms, including passive DropTail, is characterized as a fundamental transmission control protocol with CUBIC congestion control (TCP CUBIC) architectural boundary rather than an algorithmic failure. These findings established that optimized RED can outperform CoDel in latency-sensitive networks.
