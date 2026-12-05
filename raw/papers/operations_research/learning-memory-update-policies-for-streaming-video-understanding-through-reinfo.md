---
title: "Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning"
authors: "Xiaokun Sun, Shida Wang, Zhou Tao, Xiang Chen, Yalong Guan"
year: 2026
citations: 0
paper_type: "primary"
domain: "operations_research"
fetched: "2026-12-06T06:05:45.526546"
doi: "https://doi.org/10.48550/arxiv.2612.04928"
openalex_id: "https://openalex.org/W7242542410"
source_api: "openalex"
---

# Learning Memory Update Policies for Streaming Video Understanding through Reinforcement Learning

**著者**: Xiaokun Sun, Shida Wang, Zhou Tao, Xiang Chen, Yalong Guan
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: オペレーションズリサーチ

## Abstract

Streaming video understanding requires compact memory that preserves useful information as new observations arrive. Existing training-free methods often compress visual memory using heuristic criteria, while conventional KV-cache pruning has limited applicability to the linear-attention layers of hybrid backbones. We propose MURL (Memory Update Reinforcement Learning), a framework that learns visual-token retention policies for recursive memory updates through reinforcement learning. With the vision-language backbone frozen, a lightweight selector scores tokens from retained history and newly arrived observations. A history gate combines current contextual scores with stored importance estimates to guide repeated compression. We train the policy using video-level caption feedback from a frozen backbone. Experiments with Qwen3.5-4B and Qwen3.5-9B on StreamingBench, OVO-Bench and Video-MME under a streaming protocol demonstrate the effectiveness of learned memory updates for streaming video understanding.
