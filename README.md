# Pavement Digital Twins, AI Metrology & Open Reporting Hub

[![ORCID](https://img.shields.io/badge/ORCID-0000--0002--1245--4689-a6ce39?logo=orcid&logoColor=white)](https://orcid.org/0000-0002-1245-4689)
[![Google Scholar](https://img.shields.io/badge/Google%20Scholar-112%20citations%20%7C%20h--index%205-4285F4?logo=google-scholar&logoColor=white)](https://scholar.google.com/citations?user=QW77YRoAAAAJ&hl=en)
[![Zenodo DOI](https://img.shields.io/badge/DOI-10.5281%2Fzenodo.XXXXXXX-blue)](https://zenodo.org/) <!-- Replace after Zenodo-GitHub release -->
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](LICENSE)

Public companion repository maintained by **Dr. Mohammad Amin Talaghat** (Ph.D., Amirkabir University of Technology; Research Assistant, University of Oulu — DigiPave) for reusable reporting checklists, architecture references, citation metadata, and SEO/identity assets.

> **Scope & Privacy Notice:** This repository contains **only** public metadata, reusable checklists, and open citation references. No confidential partner datasets (e.g., VTI raw sensor logs) or private repositories are included.

## Featured Open-Access & Core Publications

| Year | Title | Venue | Identifier |
| --- | --- | --- | --- |
| 2026 | *An implemented AI-driven digital twin architecture for proactive pavement maintenance in Finland* | Scientific Reports (OA) | [`10.1038/s41598-026-46719-z`](https://doi.org/10.1038/s41598-026-46719-z) |
| 2026 | *Fully Automated Pavement Crack Quantification and PCI Estimation via a Digital Twin-Ready Vision-Based Deep Learning Pipeline* | Results in Engineering (OA) | [`10.1016/j.rineng.2026.111659`](https://doi.org/10.1016/j.rineng.2026.111659) |
| 2026 | *Road Pavement Digital Twin: A Blueprint with a Case Study* | ASCE J. Comput. Civ. Eng. | [`10.1061/JCCEE5.CPENG-7187`](https://doi.org/10.1061/JCCEE5.CPENG-7187) |
| 2026 | *Hybrid MLP-LSTM deep predictive modeling of pavement distress severity and density and condition indices* | Int. J. Pavement Eng. | [`10.1080/10298436.2026.2624565`](https://doi.org/10.1080/10298436.2026.2624565) |
| 2025 | *Enhancing pavement distress segmentation model with diffusion-based generative AI: a digital twin perspective* | Int. J. Pavement Eng. | [`10.1080/10298436.2025.2540076`](https://doi.org/10.1080/10298436.2025.2540076) |
| 2024 | *Digital twin technology for road pavement* | Automation in Construction | [`10.1016/j.autcon.2024.105826`](https://doi.org/10.1016/j.autcon.2024.105826) |
| 2022 | *Development of a Management System to Improve the Energy Efficiency of Public Buildings by Integrating IoT and BIM* | Lean Construction Journal (OA) | [`10.60164/54i5b7h5h`](https://doi.org/10.60164/54i5b7h5h) |

Complete BibTeX/RIS archive: <https://atalaghat.github.io/papers/>

## Repository Contents

- `CITATION.cff` — Standard Citation File Format (v1.2.0) metadata for GitHub and Zenodo.
- `checklists/digital_twin_reporting_checklist.md` — Practical minimum reporting checklist covering **FBG/sensing-to-PMS mapping**, **measurement-aware crack segmentation**, and **Digital Twin / BIM compliance (DT-ACC) readiness**.
- `site_seo/atalaghat_redirect.html` — Lightweight HTML redirect stub for `/atalaghat/` → `https://atalaghat.github.io/papers/`.
- `site_seo/person_schema_jsonld.html` — Schema.org `Person` JSON-LD snippet linking ORCID, Google Scholar, Wikidata, GitHub, and `alternateName` variants (`Telaghat`, `M. A. Talaghat`).
- `outreach_emails_drafts.md` — Draft outreach emails prepared locally (**not sent**) referencing verified December 2026 publications.

## How to Cite

Use GitHub's **"Cite this repository"** button (powered by `CITATION.cff`), or link the repository release via Zenodo once minted.

## Quick Setup After Uploading

1. Create a public GitHub repository (e.g., `atalaghat/pavement-dt-open-hub`) and upload this folder's contents **except** `outreach_emails_drafts.md` (keep drafts private/local!).
2. Connect the repository to [Zenodo](https://zenodo.org/) and publish release `v1.0.0` to mint a permanent DOI.
3. Replace `10.5281/zenodo.XXXXXXX` in `README.md` with the minted Zenodo DOI.
