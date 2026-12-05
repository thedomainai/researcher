---
title: "Trustworthy management of third-party AI components in digital power grid platforms: a multi-view traceability verification model"
authors: "Heyang Sun, Yang Liu, Qi Liu, Shuai Ren, Jingzhao Luan"
year: 2026
citations: 0
paper_type: "primary"
domain: "operations_management"
fetched: "2026-12-06T06:05:09.940183"
doi: "https://doi.org/10.1186/s42162-026-00714-w"
openalex_id: "https://openalex.org/W7242376696"
source_api: "openalex"
---

# Trustworthy management of third-party AI components in digital power grid platforms: a multi-view traceability verification model

**著者**: Heyang Sun, Yang Liu, Qi Liu, Shuai Ren, Jingzhao Luan
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: オペレーション管理

## Abstract

The digital transformation of power systems has promoted the integration of artificial intelligence components into grid monitoring, operation optimization, and intelligent service platforms. However, third-party AI components introduced into digital power grid platforms usually involve multiple sources, complex dependencies, and dynamic execution behaviors, which makes it difficult to ensure the credibility of component origins and deployment processes. Existing verification methods mainly rely on version comparison, vulnerability scanning, or single signature checking, and cannot effectively associate the evidence relationships among component publishers, source repositories, build artifacts, dependency chains, and runtime calls. To address this problem, this paper proposes a multi-view traceability verification model for trustworthy management of third-party AI components in digital power grid platforms. The model integrates software bill of material, release signature, build hash, repository records, dependency information, and runtime logs to construct a publisher-component-artifact-dependency-call traceability graph. A multi-view graph attention mechanism is designed to extract source consistency, dependency credibility, and behavior deviation features, while a dynamic confidence threshold is introduced to achieve adaptive verification under changing evidence conditions. Experiments conducted on simulated digital power grid AI service environments and open-source component samples demonstrate that the proposed model achieves 97.26% verification accuracy and 96.71% recall for high-risk components. The proposed approach provides a lifecycle-oriented trust management mechanism for AI components in digital power infrastructures, supporting reliable deployment and continuous operation of AI-enabled energy information services.
