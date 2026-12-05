---
title: "Global AI Dataset (GAID) dataset w2 v1, 1946–2026"
authors: "Jason Hung"
year: 2026
citations: 0
paper_type: "primary"
domain: "international_business"
fetched: "2026-12-06T06:05:15.158878"
doi: "https://doi.org/10.7910/dvn/co99mb"
openalex_id: "https://openalex.org/W7242393869"
source_api: "openalex"
---

# Global AI Dataset (GAID) dataset w2 v1, 1946–2026

**著者**: Jason Hung
**年**: 2026 | **被引用数**: 0
**タイプ**: primary | **分野**: 国際経営

## Abstract

Overview: The wave 2, version 1 (w2 v1) of the Global AI Dataset (GAID) dataset presents a new compilation of country-level AI data from 126 sources published or updated in 2025 and 2026, after source discovery, legal review, standardisation, cleaning and deduplication. Spanning 1946 to 2026, it widens Wave 1 from 11 sources to 126, drawing on international organisations, national statistical and research bodies, academic projects, surveys and industry reports, including the OECD, the World Bank, the International Telecommunication Union (ITU), the UNESCO Institute for Statistics, the World Intellectual Property Organization (WIPO), Eurostat, the International Energy Agency (IEA), Epoch AI, the Stanford AI Index and the Emerging Technology Observatory (CSET). Data Quality & Integrity: Harmonised Longitudinal Structure: Data from all sources are consolidated into one long-format (tidy) file, with one row per country, year and metric, ready for R, Stata, Python and SPSS. The file keeps the eleven columns of the Wave 1, Version 2 master file in the same order, so code written for Wave 1 reads it unchanged, and adds five columns: Source_ID, Source_Kind, Domain, Unit and Note. Geographic Standardisation: 4,833,438 observations across 250 countries and territories, each mapped to an ISO 3166-1 alpha-3 code, with the same country names as Wave 1 for the countries both waves cover. Regional, income-group and world aggregates are excluded. Values as Published: Values are taken from each source without rescaling, imputation or interpolation. Where a value was derived, the Note column says how. Deduplication: Sources that publish the same figures were compared cell by cell, and 855 duplicate rows were removed. No source has two rows for the same metric, country and year. Continuity with Wave 1: Series carried over from Wave 1 were compared value by value. The metadata files w1_value_differences.csv and w1_renamed_series.csv list the differences and the renamed series. The Wave 1 files are unchanged. Dataset Scope (Wave 2, Version 1): Temporal Range: 1946 – 2026 (94 per cent of observations from 1998 onwards) Geographic Scope: 250 Countries/Territories Indicator Density: 24,622 unique metrics Observation Count: 4,833,438 rows Sources: 126 Thematic Domains: Adoption; Composite indices; Compute infrastructure; Data governance; Digital foundations; Energy and environment; Inclusion; International cooperation; Investment; Labour; Military AI; Models and benchmarks; Open source and developers; Patents; Policy and regulation; Public opinion; Public sector AI; Research; Responsible AI; Semiconductors and supply chain; Talent and education; Trade. Technical Usage Note: Researchers must consult the accompanying codebook (CODEBOOK_w2_v1.pdf) for variable definitions, the Categorical Metric Dictionary (types, units and definitions for all 24,622 metrics), processing rules and notes on each source. The master file is provided as gaid_w2_v1_master.csv.gz (the CSV compressed with gzip; about 2.5 GB unpacked, more rows than a spreadsheet can hold) and as gaid_w2_v1_master.parquet; both hold the same rows. Licences and Attribution: The GAID dataset is released under CC BY-NC 4.0. Each source keeps its own terms, which the sources table records with the URL where they were read. Users must cite the original source of any values they use and follow that source's terms; the licence review of each source is in codebook/gaid_w2_v1_legal_review.csv. Compilation Pipeline: One extractor per source, or per family of sources (code_folder/extract/), followed by the build steps in code_folder/tools/: source classification, overlap checks, field checks, assembly and deduplication, licence review, comparison with Wave 1 and the codebook.
