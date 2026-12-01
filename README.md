# 01 | FDA AI Medical Device Predicate-Device Bottleneck Benchmark

## Research Question
Does regulatory clearance via the FDA 510(k) substantial-equivalence pathway create hidden **predicate-lineage contagion** among AI/ML-enabled medical devices—and can network-pooled post-market surveillance outperform direct device-level recall monitoring?

## Dataset & Provenance
- **Primary Registry:** [FDA Artificial Intelligence and Machine Learning (AI/ML)-Enabled Medical Devices List](https://www.fda.gov/medical-devices/artificial-intelligence-enabled-medical-devices/list-artificial-intelligence-enabled-medical-devices) (`1,578–1,614` cleared devices through September 2026).
- **Clearance & Recall APIs:** [openFDA 510(k) API](https://open.fda.gov/apis/device/510k/), [openFDA Device Recall API](https://open.fda.gov/apis/device/recall/), [openFDA Device Enforcement API](https://open.fda.gov/apis/device/enforcement/), and [openFDA Adverse Event API](https://open.fda.gov/apis/device/event/).
- **Clustering Structure:** `307` firm clusters, `254` connected predicate-component clusters, and `387` firm-by-component intersections (Version 7 locked specification).

## Key Quantitative Findings

| Specification / Metric | Estimate | Uncertainty / Significance | Interpretation |
| :--- | :---: | :---: | :--- |
| **Post-Clearance Upstream Recall (Primary Cox PH)** | `HR = 2.479` | `SE = 0.3641`, `95% CI [1.215, 5.061]`, `p = 0.0126` | Upstream predicate recalls more than double downstream hazard |
| **IPW Trimmed Sensitivity (Cap 4.0)** | `HR = 2.366` | `p = 0.0117` | Robust to inverse-probability weighting |
| **IPW Trimmed Sensitivity (Cap 3.0)** | `HR = 2.261` | `p = 0.0112` | Robust under stricter propensity trimming |
| **Accumulated Recalled Ancestry** | `HR = 1.721` | `95% CI [1.182, 2.506]`, `p = 0.0046` | Cumulative lineage exposure increases recall risk |
| **Transparency Dimension 1 (Disclosure Buffer)** | `HR = 0.337` | `95% CI [0.150, 0.759]`, `p = 0.0086` | Higher transparency correlates with 66.3% lower hazard |
| **Joint Proportional Hazards Diagnostic (22 Covariates)** | `LRT χ²(11) = 2.493` | `p = 0.9959` | No evidence of proportional-hazards violation |
| **OOS Recall Detection (2022–2026): Network-Pooled vs. Direct** | `12.50%` vs. `3.75%` | `10/80` vs. `3/80`; Exact McNemar `p = 0.0156` | **3.3x lift** in recalled-device detection sensitivity |
| **OOS Device-Level Alarm Rate (2022–2026)** | `2.44%` vs. `2.04%` | `36/1,474` vs. `30/1,474`; Exact McNemar `p = 0.0312` | Minimal `+0.40 pp` alarm overhead |

## Visualizations

### 1. Predicate-Ancestry Recall Contagion & Transparency Hazard Ratios
![FDA Cox PH Hazard Ratios](charts/01_cox_hazard_ratios.png)

### 2. Out-of-Sample Post-Market Surveillance Performance (2022–2026)
![FDA OOS Surveillance Detection](charts/02_oos_surveillance_detection.png)

## Econometric Specification
- **Survival Model:** Time-dependent Cox proportional hazards model with two-way Cameron–Gelbach–Miller (CGM) multi-way cluster-robust covariance across firm and predicate-component clusters.
- **Surveillance Backtest:** Out-of-sample 2022–2026 evaluation comparing direct device recall alerts against predicate-graph pooled alerts using exact McNemar paired tests.
