---
title: "FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation"
authors: "Jialin Ying, Guohua Wu, Yihuan Liao"
year: 2026
citations: 0
paper_type: "primary"
domain: "complexity_science"
fetched: "2026-12-06T06:01:01.568953"
arxiv_id: "http://arxiv.org/abs/2612.05478v1"
source_api: "arxiv"
categories: "cs.RO, cs.MA"
---

# FSC-PPO: Multi-Agent Reinforcement Learning on ORCA Feasible Velocity Sets for Safe Navigation

**著者**: Jialin Ying, Guohua Wu, Yihuan Liao
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 複雑系科学

## Abstract

In multi-agent systems such as warehouse mobile robots, drone swarms, and autonomous vehicle fleets, agents must avoid collisions and reach their goals cooperatively using only local sensing. However, existing safe reinforcement learning methods either rely on heuristic reward shaping, expected cost constraints, or learned barrier functions whose safety is difficult to verify rigorously, or apply post-hoc projection to policy outputs, introducing gradient aliasing and entropy regularization distortion. To address these limitations, we propose Feasible-Set-Coordinate Proximal Policy Optimization (FSC-PPO). Each agent constructs its feasible velocity set online, uses a gauge map to establish a bijection between a fixed latent sampling space and the interior of the feasible velocity set, and invokes a fallback mechanism when the set is degenerate or empty. This enables the policy to sample and train directly within the feasible velocity set, so that safety is governed structurally by the set construction. Theoretical analysis establishes problem equivalence before and after the mapping, derives online-checkable safety criteria, and bounds the suboptimality gap of the restricted policy class. Experiments demonstrate that FSC-PPO achieves high safety alongside superior sample efficiency and task completion, and generalizes zero-shot to substantially larger teams.
