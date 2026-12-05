---
title: "Normative Learning with Mechanical Conscience against Emergent Risk in Distributed Collaborative Intelligence"
authors: "Munkhdegerekh Batzorig, Purevbaatar Ganbold, Kyungbin Park, Pilkong Jeong, Kangbin Yim"
year: 2026
citations: 0
paper_type: "primary"
domain: "complexity_science"
fetched: "2026-12-06T06:01:05.541652"
arxiv_id: "http://arxiv.org/abs/2612.03487v1"
source_api: "arxiv"
categories: "cs.AI, cs.LG, cs.MA"
---

# Normative Learning with Mechanical Conscience against Emergent Risk in Distributed Collaborative Intelligence

**著者**: Munkhdegerekh Batzorig, Purevbaatar Ganbold, Kyungbin Park, Pilkong Jeong, Kangbin Yim
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 複雑系科学

## Abstract

Emergent properties, system-level behaviours that no component was designed to produce, arise in learning machines far faster than in nature. In distributed collaborative intelligence (DCI), this makes emergent risk unavoidable: agents acting sensibly by their own objectives can, together and over time, produce outcomes no one intended and no static rule anticipated. Our earlier work introduced mechanical conscience (MC), a trajectory-level normative framework in which a context-dependent deviation signal, mechanical guilt, accumulates when norms are violated, and used it as a runtime filter. This paper develops normative learning with MC: without changing its equations, the MC functional shapes agents during reinforcement learning, with guilt kept separate from task reward. Norms are evaluated by a classifier learned from observed outcomes, so guilt arises only for foreseeable harm, and pairwise norms express duties to help as well as to refrain. We evaluate MC in Stone Island, a multi-agent common-pool environment with hidden collapse thresholds and survival deadlines. Without MC, agents over-extract and abandon the most vulnerable agent (1% joint success). Static rules (quotas, bans, constrained RL with a fixed constraint) never exceed 3% success, and quota-trained policies collapse the island in up to 95% of episodes once the rule is removed. Agents trained with MC reach 81% success with 4% collapse while acting without MC, and keep 84% after six million steps. Per-agent guilt correlates at -0.92 with joint success across 45 checkpoints and falls on agents able to help, making it a usable audit signal. We also report two exploitable norm designs and a relapse under a loose guilt budget.
