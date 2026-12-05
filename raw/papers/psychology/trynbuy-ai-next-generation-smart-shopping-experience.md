---
title: "TryNBuy AI: Next-Generation Smart Shopping Experience"
authors: "Jeevitha S1, Bindushree SY2, Neha H3, Hemalatha B4, Anasuya NJ5"
year: 2026
citations: 0
paper_type: "primary"
domain: "psychology"
fetched: "2026-12-06T06:01:20.420361"
doi: "https://doi.org/10.5281/zenodo.24769836"
openalex_id: "https://openalex.org/W7242438969"
source_api: "openalex"
---

# TryNBuy AI: Next-Generation Smart Shopping Experience

**著者**: Jeevitha S1, Bindushree SY2, Neha H3, Hemalatha B4, Anasuya NJ5
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 心理学

## Abstract

Online fashion shopping can be difficult when product search is limited to rigid filters, recommendations are generic, and shoppers cannot preview garments on their own photographs. This paper presents TryNBuy AI, a full-stack fashion ecommerce application that integrates multi-modal product discovery, personalized recommendations, a tool-driven shopping assistant, 2D virtual try-on, voice interaction, and accessibility controls. The platform uses a React 18 frontend, an asynchronous FastAPI backend, and SQLite persistence. Naturallanguage queries are normalized and parsed for budget, color, category, and gender constraints, which filter the catalog; the remaining products are ranked by TF-IDF cosine similarity plus a small product-rating term. Visual retrieval compares image descriptors, including HSV color histograms, Sobel texture features, and Hu-moment shape descriptors. The shopping assistant accesses catalog and commerce functions through validated tools, with confirmation steps for consequential cart and checkout actions. The try-on module is a geometric 2D pipeline that fits the catalog garment photograph to the user’s body landmarks, with user-adjustable garment position and size. The project-reported evaluation includes 95.7% natural-language search accuracy, 153 passing backend tests, and 56 passing automated accessibility checks; these figures are project-reported and require independent reproduction. This paper summarizes the design, implementation, evaluation scope, and limitations of the system.
