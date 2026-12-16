# The Telehealth Access Paradox

**County-level analysis of overlapping broadband gaps, mental health provider shortages, poverty, and depression prevalence across 2,956 U.S. counties.**

## Overview

Telehealth is often proposed as a solution for mental health provider deserts, yet the counties lacking clinicians frequently lack reliable home internet. This project merges public health, socioeconomic, and workforce datasets across **2,956 U.S. counties** to measure how often broadband gaps and mental health provider shortages overlap—and whether those combined barriers track with higher poverty and depression prevalence.

## Data Sources

All datasets were standardized and merged using 5-digit county FIPS codes after excluding counties with missing depression estimates:

| Source | Variables Extracted |
| :--- | :--- |
| **CDC PLACES** | Age-adjusted adult depression prevalence |
| **U.S. Census Bureau ACS (2024 5-Year)** | Households without broadband subscriptions (%); population below poverty line (%) |
| **HRSA HPSA** | Whole-county geographic Mental Health HPSA designations and severity scores |

## Methodology

1. **Barrier Definitions:** Counties in the top quartile ($\ge$75th percentile) for broadband subscription gaps and depression prevalence were flagged as high-gap and high-depression, respectively. To avoid circularity when comparing health outcomes, the primary **overlapping access-barrier group** ($n = 511$) was defined strictly by top-quartile broadband gaps plus a whole-county geographic Mental Health HPSA designation.
2. **Statistical Testing:** Compared barrier vs. non-barrier counties using Welch’s two-sample t-tests, Cohen’s $d$ effect sizes, and multiple linear regression (`statsmodels`, `SciPy`).
3. **Predictive Modeling & Interpretation:** Trained an `XGBoost` regressor evaluated via 5-fold cross-validation (MAE and $R^2$) and used `SHAP` values to inspect feature contributions.

## Key Findings

### Geographic Overlap & Poverty Disparities
* **Three-way overlap:** **109 counties (3.69%)** fell into the top quartile for both broadband gaps and depression prevalence while holding a whole-county Mental Health HPSA designation—led by **Louisiana (29 counties)**.
* **Poverty gap:** Counties with overlapping broadband and provider barriers ($n = 511$) had a mean poverty rate of **18.87%**, compared to **13.09%** in non-barrier counties—a **5.78 percentage-point** gap with a large effect size (**Cohen’s $d = 1.06$**).

### The Depression Paradox
* Barrier counties had a slightly *lower* mean reported depression prevalence (**23.59%**) than non-barrier counties (**24.16%**). While statistically significant due to sample size, the practical difference was negligible (**Cohen’s $d = -0.164$**).
* In multiple linear regression, poverty and broadband gaps showed positive associations with depression prevalence while HPSA scores showed a negative association, though the linear model explained very little variance overall (**$R^2 = 0.044$**).

### XGBoost & SHAP Results
* **Performance:** Test MAE of **2.50 percentage points**, Test **$R^2 = 0.151$**, and 5-fold cross-validated mean **$R^2 = 0.140$**.
* **Feature influence:** `SHAP` ranked **broadband subscription gap** as the strongest predictor of county-level depression prevalence, followed by **whole-county HPSA score** and **HPSA designation status**.

## Limitations & Caveats

* **Ecological & observational design:** County-level aggregates cannot establish individual-level causal relationships.
* **Measurement proxies:** ACS measures household *adoption* (which reflects affordability as well as infrastructure), and HRSA geographic HPSAs exclude population- or facility-based shortages. Furthermore, lower reported depression in provider-shortage counties may reflect underdiagnosis rather than lower true morbidity.
* **Temporal alignment & explanatory power:** Source datasets span slightly different reporting windows, and the modest $R^2$ confirms that county-level depression prevalence is driven largely by factors outside these structural access variables.

## Repository Contents

* `telehealthaccessparadox.ipynb` — End-to-end data ingestion, FIPS merging, statistical tests, XGBoost/SHAP modeling, and figures.
* `README.md` — Methodology and summary of findings.

*Disclaimer: Independent research project using public datasets; findings reflect statistical associations rather than clinical or causal claims.*
