---
title: "AN EXPLAINABLE HYBRID AI AND LARGE LANGUAGE MODEL FRAMEWORK FOR ROOT CAUSE IDENTIFICATION AND INTELLIGENT RECOVERY RECOMMENDATION IN ENTERPRISE DATA PIPELINES"
authors: "Somnath Jadhav"
year: 2026
citations: 0
paper_type: "primary"
domain: "behavioral_economics"
fetched: "2026-12-06T06:01:29.285802"
doi: "https://doi.org/10.5281/zenodo.24736165"
openalex_id: "https://openalex.org/W7242119277"
source_api: "openalex"
---

# AN EXPLAINABLE HYBRID AI AND LARGE LANGUAGE MODEL FRAMEWORK FOR ROOT CAUSE IDENTIFICATION AND INTELLIGENT RECOVERY RECOMMENDATION IN ENTERPRISE DATA PIPELINES

**著者**: Somnath Jadhav
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 行動経済学

## Abstract

Enterprise data pipelines increasingly depend on distributed services, orchestrators, message brokers, storage platforms and transformation engines. Failures in these environments may emerge as delayed ingestion, schema incompatibility, resource saturation, failed dependencies, malformed records or cascading service degradation. Conventional monitoring can detect symptoms, but often leaves engineers to correlate logs, metrics and traces manually, identify the underlying cause and select a safe recovery action. This paper proposes an explainable hybrid artificial intelligence and large language model (LLM) framework that integrates deterministic operational rules, machine-learning anomaly detection, multi-modal evidence correlation, root-cause ranking and retrieval-augmented recovery recommendation. The framework is designed around two complementary public AIOps datasets: GAIA, which provides multi-modal microservice telemetry and recorded anomaly injections, and the AIOps Challenge 2020 dataset, which provides business metrics, infrastructure metrics, distributed traces and fault records. GAIA is used as the principal development benchmark, while AIOps Challenge 2020 supports independent cross-dataset evaluation. A temporal service-evidence graph links incident windows to anomalous metrics, log events, trace spans, service dependencies and candidate causes. A constrained LLM retrieves approved runbook procedures and produces evidence-cited recommendations with prerequisites, risk levels, rollback steps and verification tests. Human approval is retained for consequential actions. The paper formalizes the framework, defines data preparation and evaluation protocols, and specifies detection, diagnosis, explanation, recommendation-quality and safety measures. The proposed design contributes an auditable bridge between AIOps diagnosis and controlled recovery, while distinguishing benchmark-supported fault localization from pipeline-specific recovery actions that require domain-grounded runbooks.
