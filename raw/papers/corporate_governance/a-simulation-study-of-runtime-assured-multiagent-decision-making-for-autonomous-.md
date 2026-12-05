---
title: "A Simulation Study of Runtime-Assured Multiagent Decision Making for Autonomous Emergency Landing"
authors: "Olga Torstensson, Dmytro Prokopovych-Tkachenko, Yuliia Kovalenko, Yevhen Volkov, Iurii Zhurov"
year: 2026
citations: 0
paper_type: "primary"
domain: "corporate_governance"
fetched: "2026-12-06T06:04:03.235455"
doi: "https://doi.org/10.3390/electronics15235675"
openalex_id: "https://openalex.org/W7242414941"
source_api: "openalex"
---

# A Simulation Study of Runtime-Assured Multiagent Decision Making for Autonomous Emergency Landing

**著者**: Olga Torstensson, Dmytro Prokopovych-Tkachenko, Yuliia Kovalenko, Yevhen Volkov, Iurii Zhurov
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: コーポレートガバナンス

## Abstract

Transferring control to onboard automation when a crew is incapacitated or deliberately misuses controls requires both evidence-based activation and constrained planning. We present a simulation study combining bounded, hypothesis-specific fusion of six evidence channels with a five-agent diversion planner and deterministic runtime assurance (RTA). A learned trajectory-anomaly detector contributes to activation but cannot trigger it alone. The planner uses explicit utilities, tools and event-driven re-planning; no large language model is evaluated. Public FZ1073 reports inform one held-out scenario family, while all performance measurements use synthetic episodes. Across 300 held-out takeover episodes, median confirmation latency was 60 s. No false activation occurred in 600 normal test hours, corresponding to an approximate 95% upper rate bound of 5.0 × 10−3 h−1. The 10−7 h−1 design target is reported only as a model-based extrapolation, accompanied by tail diagnostics; in 2000 independent stress-test hours, 45 false activations occurred. In 1500 paired diversion scenarios, the protected planner achieved 95.9% acceptable landings versus 94.4% for a fixed baseline (paired McNemar p = 0.018). At a planner-fault probability of 0.20 per cycle, unsafe outcomes were 7.5% with combined RTA and envelope protection versus 18.5% without either mechanism (difference −11.0 percentage points, 95% CI −15.6 to −6.4). These results support further evaluation of the architecture within the modelled conditions; a factorial ablation separates the contributions of route checking and envelope protection, but the results do not establish aircraft-level safety, certification or operational readiness.
