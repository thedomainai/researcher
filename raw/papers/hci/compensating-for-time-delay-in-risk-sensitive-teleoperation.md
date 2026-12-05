---
title: "Compensating for Time Delay in Risk-Sensitive Teleoperation"
authors: "Mason O. Smith, Ash Srivastava, Chinmay Amrutkar, Wenlong Zhang"
year: 2026
citations: 0
paper_type: "primary"
domain: "hci"
fetched: "2026-12-06T06:02:49.309497"
arxiv_id: "http://arxiv.org/abs/2612.06236v1"
source_api: "arxiv"
categories: "cs.RO, cs.HC"
---

# Compensating for Time Delay in Risk-Sensitive Teleoperation

**著者**: Mason O. Smith, Ash Srivastava, Chinmay Amrutkar, Wenlong Zhang
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: HCI

## Abstract

Teleoperated robots are subject to bidirectional network delay: the operator's downlink observations and uplink commands reach their destinations late. This work posits that operators compensate for the downlink delay by forming an uncertain belief about the undelayed state and choosing a risk-sensitive action for that state. The robot must then compensate for the uplink delay by using a human model to predict the operator's undelayed action. Because the state is uncertain, every operator action is a decision under risk. Human models that assume a (noisy-)rational operator or require substantial prior data do not account for the operator's risk preferences, which can lead to robot execution that is misaligned with the operator. This paper extends Risk-Sensitive Theory of Mind (RS-ToM) to continuous state and action spaces and uses it to compensate for the uplink delay in line with the operator's risk preferences. A finite set of Soft Actor-Critic policies, each conditioned on a point in a space of Cumulative Prospect Theory parameters, is mixed at runtime to predict actions across a continuous spectrum of risk-sensitive behavior, and a confidence-gated shared control strategy fuses this prediction with the delayed command. Simulated experiments show that Bayesian linear regression (Bayes-LR) is the most accurate approach to mixing the policies. In a between-subjects study, N = 14 participants teleoperated a TurtleBot 4 while either an RS-ToM or a risk-neutral partner compensated for the delay. Compared with the risk-neutral partner, the RS-ToM partner agreed more closely with operator commands, was perceived as more aligned with their risk preferences, was viewed as more trustworthy, and built trust over time, without degrading task performance.
