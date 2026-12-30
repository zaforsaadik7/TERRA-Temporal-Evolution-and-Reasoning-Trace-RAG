# TERRA: Unifying Event Evolution Graphs and Generic Procedural Scaffolds via Semantic Entailment

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/Code_License-MIT-green.svg?style=for-the-badge)](LICENSE)
[![Data License: CC BY 4.0](https://img.shields.io/badge/Data_License-CC_BY_4.0-blue.svg?style=for-the-badge)](DATA_AVAILABILITY_AND_LICENSING.md)

Official code, evaluation scripts, benchmark definitions, and reproducibility artifacts for:

> **Unifying Event Evolution Graphs and Generic Procedural Scaffolds via Semantic Entailment: A Dual-Phase Architecture for Judicial GraphRAG**
>
> Md. Emam Zafor Saadik¹, Muhammad Raihan Molla¹, Ahmed Shafkat¹, Bijon Mallik¹, Md. Motaharul Islam²\*, Eraj Khan³\*, and Arshad Ali⁴
>
> ¹ Department of Computer Science and Engineering, Bangladesh University of Business and Technology, Dhaka, Bangladesh  
> ² Department of Computer Science and Engineering, United International University, Dhaka, Bangladesh (`motaharul@cse.uiu.ac.bd`)  
> ³ Faculty of Computer Information Science, Higher Colleges of Technology, Abu Dhabi, United Arab Emirates (`ekhan@hct.ac.ae`)  
> ⁴ Faculty of Computer and Information Systems, Islamic University of Madinah, Al Madinah Al Munawarah, Saudi Arabia

---

## Overview

**TERRA** is an experimental dual-phase GraphRAG pipeline for historical U.S. Supreme Court (SCOTUS) precedent retrieval over 20,000 public-domain opinions (1850–1980).

- **Offline Phase (Corpus & Index Construction):** Builds a directed chronological **Event Evolution Graph (EEG)** (`CITES` and curated `OVERRULES` edges) and indexes each opinion alongside a **generic five-step procedural scaffold** (a fixed procedural template—not case-specific legal reasoning) in ChromaDB.
- **Online Phase (Routing, Retrieval & Entailment Verification):** A small language model router classifies queries as `EASY` (anchor retrieval) or `HARD` (two-hop citation-graph expansion), followed by an entailment grader (`NLI Smart Grader`) that checks retrieved evidence before generation and triggers safety refusals when evidence is insufficient.
- **Scope:** TERRA is an experimental retrieval and evaluation framework. Automated faithfulness, refusal, and temporal-leakage metrics do not substitute for licensed-practitioner validation.

---

## Data & Artifact Availability

- **Kaggle Dataset Archive (Version 5):** [https://www.kaggle.com/datasets/zaforsaadik/terra-scotus-10k-20k-review](https://www.kaggle.com/datasets/zaforsaadik/terra-scotus-10k-20k-review)
- **Source Opinions (Public Domain, 17 U.S.C. § 105):** [CourtListener Bulk Data](https://www.courtlistener.com/bulk-data/) and [Harvard Caselaw Access Project (CAP)](https://case.law/).
- **Checksums & Licensing:** See [`DATA_AVAILABILITY_AND_LICENSING.md`](DATA_AVAILABILITY_AND_LICENSING.md) and [`RELEASE_MANIFEST_v1.0.md`](RELEASE_MANIFEST_v1.0.md) for verified SHA-256 checksums across all released artifacts.

---

## Key Reviewer & Reproducibility Files

| Area | Repository Paths |
|---|---|
| Core pipeline & CLI | `ask_terra.py`, `ingest_and_build.py`, `graph_analytics.py`, `audit_graph.py`, `app.py` |
| 350-query benchmark & baselines | `terra_350_benchmark.json`, `eval_terra.py`, `eval_terra_expanded.py`, `eval_terra_ablation.py`, `baselines/` |
| Temporal-leakage stress test | `data/temporal_leakage_dual_judged.json`, `data/temporal_leakage_eval_raw.json`, `data/temporal_leakage_probe_50.json`, `scripts/evaluate_temporal_leakage_judges.py`, `scripts/analyze_temporal_leakage_results.py`, `scripts/audit_temporal_leakage_forensics.py` |
| Statistical generation & audits | `scripts/generate_stats_v2.py`, `scripts/`, `tests/` |
| Release manifest & licensing | `DATA_AVAILABILITY_AND_LICENSING.md`, `RELEASE_MANIFEST_v1.0.md`, `RELEASE_MANIFEST_v1.0.json` |

---

## Environment Setup

All credentials are kept locally in `.env` (git-ignored):

```bash
cp .env.example .env
pip install -r requirements.txt
```

Populate `.env` with your inference endpoint / API credentials as documented in `.env.example`, then run the pipeline or evaluation scripts:

```bash
python ingest_and_build.py
python ask_terra.py
python eval_terra.py
```

---

## Repository Maintainers

- **Md. Emam Zafor Saadik** ([@zaforsaadik7](https://github.com/zaforsaadik7))
- **Muhammad Raihan Molla** ([@raihan12121](https://github.com/raihan12121))

---

## Acknowledgement & Funding

- **Acknowledgement:** The authors are grateful to the Peer Research Lab, Dhaka, Bangladesh, for their constant encouragement and support during the course of this research. The authors acknowledge that the collaborative environment provided by them played an important role in completing this research.
- **Funding:** This research work was funded by the Institute for Advanced Research Publication Grant of United International University (Ref. No.: IAR-2026-Pub-070) and the Higher Colleges of Technology, Baniyas Campus.

---

## License

- **Codebase:** MIT License
- **Team-created datasets, graphs & evaluation derivatives:** Creative Commons Attribution 4.0 International (CC BY 4.0)
- **U.S. Supreme Court source opinions:** Public Domain (17 U.S.C. § 105)
