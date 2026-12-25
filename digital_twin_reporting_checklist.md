# Minimum Reporting Checklist for Pavement Digital Twins, Sensing-to-PMS Pipelines & Vision Metrology

A compact, reproducible checklist intended for peer reviewers, graduate researchers, and infrastructure teams aligning **in-situ sensing**, **computer-vision distress quantification**, and **BIM/Digital Twin compliance workflows** with decision-ready **Pavement Management Systems (PMS)**.

---

## A. Sensing-to-PMS Chain (e.g., FBG, WIM, Geophones, Strain Gauges)

- [ ] **Output level explicitly labeled (L1–L6):** State whether the study ends at raw signal/calibration (L1), event detection (L2), calibrated physical response (L3), traffic/load estimation (L4), condition indicator/health index (L5), or an operational PMS variable/decision (L6).
- [ ] **Experimental scale & duration stated:** Distinguish lab specimens, accelerated/test tracks, short-term in-service trials (< 1 year), and multi-season in-service deployments (≥ 1 year).
- [ ] **Temperature & sensor-drift separation:** Document how thermal effects, baseline drift, progressive sensor dropouts, and sampling-rate vs. equipment-capacity differences are handled.
- [ ] **Terminology discipline:** Keep stiffness/modulus, relative bearing capacity, and legally allowable axle load strictly separated unless backed by full structural verification.
- [ ] **Independent ground truth:** Quantitatively validate against independent field references (not solely FE/analytical models or calibration loads).
- [ ] **Section-level aggregation rule:** Specify how point-sensor readings aggregate spatially and temporally to road-segment decisions.

## B. Measurement-Aware Crack Segmentation & Distress Metrology

- [ ] **Report geometric errors alongside pixel scores:** In addition to Dice/F1/mIoU, report crack **length error**, **width tolerance/error**, **missed length**, **false length**, and downstream **PCI/severity agreement**.
- [ ] **Disclose threshold selection policy:** Specify whether segmentation thresholds were tuned for pixel F1 or geometric measurement objectives, and evaluate on unseen validation splits.
- [ ] **Audit crack-free / negative images:** Report false-positive length or alarm rate on intact pavement surfaces.
- [ ] **Cross-dataset & lighting/shadow generalization:** Test beyond a single benchmark split where feasible, documenting camera GSD (mm/pixel) and calibration assumptions.
- [ ] **Compute & edge readiness:** State FLOPs/latency/precision (FP32/FP16) when claiming real-time or vehicle-mounted deployment.

## C. BIM / IFC & Digital Twin Automated Compliance Checking (DT-ACC)

- [ ] **Define lifecycle maturity clearly:** Separate conceptual frameworks, design-stage BIM rule-checking, and operational Digital Twin prototypes linked to live state updates.
- [ ] **Document rule provenance & schema mapping:** List exact code/standard clauses, ontology/knowledge-graph representation, and IFC entity mappings (e.g., IFC4 / IFC 4.3).
- [ ] **Publish minimal reproducible test cases:** Provide synthetic/anonymized geometry fixtures, deterministic evaluation metrics, and versioned `CITATION.cff` metadata so peers can reproduce compliance tests without proprietary data.

---

### Related Verified References (2024–2026)

- Talaghat, M. A., et al. (2024). *Digital twin technology for road pavement*. Automation in Construction. `https://doi.org/10.1016/j.autcon.2024.105826`
- Talaghat, M. A., et al. (2026). *An implemented AI-driven digital twin architecture for proactive pavement maintenance in Finland*. Scientific Reports. `https://doi.org/10.1038/s41598-026-46719-z`
- Talaghat, M. A., et al. (2026). *Fully Automated Pavement Crack Quantification and PCI Estimation via a Digital Twin-Ready Vision-Based Deep Learning Pipeline*. Results in Engineering. `https://doi.org/10.1016/j.rineng.2026.111659`
- Rebelo, F., Oliveira, J., Silva, H., & Oliveira e Sa, J. (2027 [pub. Dec 2026]). *From Fibre Bragg Grating Sensors to Pavement Management Decisions: A Narrative and Scoping Review of Sensing, Data Pipelines and Machine Learning*. Infrastructures, 12(1), 1. `https://doi.org/10.3390/infrastructures0004775640`
- Lako Ngueudjui, D. W., Pour Rahimian, F., & Saad, A. (2026). *Digital Twin and BIM for Automated Compliance Checking: A Systematic Review of the Missing Link and the Path Toward Generative Compliance*. ABC2. `https://doi.org/10.66408/abc2.2026.92`
