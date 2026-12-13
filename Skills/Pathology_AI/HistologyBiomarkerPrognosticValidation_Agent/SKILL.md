<!--
# COPYRIGHT NOTICE
# This file is part of the "Universal AI Agentic Skills" project.
# Copyright (c) 2026 MD BABU MIA, PhD <md.babu.mia@mssm.edu>
# All Rights Reserved.
#
# This code is proprietary and confidential.
# Unauthorized copying of this file, via any medium is strictly prohibited.
#
# Provenance: Authenticated by MD BABU MIA
-->



<!-- AUTHOR_SIGNATURE: 9a7f3c2e-MD-BABU-MIA-2026-MSSM-SECURE -->

---
name: 'histology-biomarker-prognostic-validation'
description: 'Evaluate quantitative H&E biomarkers across cancer types using patient-level aggregation, adjusted survival analysis, multiplicity control, and independent validation, informed by the HETA TCGA study.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Histology Biomarker Prognostic Validation

## Overview

Evaluate whether quantitative H&E biomarkers add prognostic information beyond clinical covariates using a reproducible, censoring-aware research workflow. The motivating HETA finding reports six biomarkers in 3,946 TCGA patients across ten cancer types; this skill supports comparable feature tables from other systems rather than wrapping a particular model. Treat retrospective TCGA associations as research evidence, not clinical validation or treatment-selection evidence.

## When to Use This Skill

- Validate slide-derived biomarkers against survival outcomes across cancer types.
- Reconcile multiple slides or specimens with patient-level outcomes.
- Compare clinical models with individual or combined histology biomarkers.
- Audit leakage, censoring, multiplicity, or unsupported validation claims.
- Design an independent cohort evaluation of a frozen prognostic model.

## Core Capabilities

1. **Extract and lock the source methods before implementation.**
   Read the versioned paper, Section 2 and relevant appendices, then inspect linked code where available. Build a methods ledger with source location, exact formula, units, tissue compartment, QC criteria, cohort exclusions, endpoint definition, aggregation, transformations, model specification, and testing procedure. Mark each entry as verified, unavailable, or a proposed extension; do not infer missing methods from the abstract. If essential definitions remain unresolved, deliver a blocked analysis specification rather than invented results.

   Source-derived definition anchors from Section 2.2 are:

   | Biomarker | Measurement |
   |---|---|
   | Mature tertiary lymphoid structures | Slide-wide mature TLS count |
   | Stromal tumor-infiltrating lymphocytes | Lymphocytes / stromal area within whole tumor region |
   | Mitosis | Mitotic figures / carcinoma area |
   | Nuclear pleomorphism | Carcinoma nuclear-area SD / mean |
   | Necrosis | Necrotic area / valid tissue area, as percentage |
   | Endothelial cells | Endothelial count / stromal area within whole tumor region |

   Study anchors: one eligible slide randomly selected per patient with fixed seed; cancer-specific Cox models for OS/PFI; age, sex, stage adjustment; within-cancer z-scores; breast PAM50 and colorectal MSI stratification; likelihood-ratio tests; unadjusted p-values. Recheck eligibility, sex exceptions, interval estimation, and readout identifiers before reproducing them. These anchors are from the [versioned methods](https://arxiv.org/html/2612.11642v1); the steps below prescribe additional validation safeguards and must not be attributed to the paper.

2. **Define cohorts and endpoints before examining effects.**
   Specify cancer taxonomy, specimen timing, primary versus recurrent disease, treatment context, eligible tissue, and inclusion/exclusion rules. Record time origin, event coding, follow-up units, censoring date, and endpoint provenance; distinguish overall survival from progression endpoints. Address delayed entry when sampling occurs after the time origin and competing events when the endpoint requires it. Produce an exclusion ledger with counts of patients, slides, events, missingness, and follow-up by cancer type; assess whether exclusions select a different population.

3. **Create an auditable slide-to-patient table.**
   Validate patient/specimen/slide joins and tissue-area units; distinguish absent signal from failed measurement. For strict reproduction, use the verified slide-selection rule. For new analyses, prespecify representative-slide selection or aggregation without looking at outcomes, and retain slide counts and reasons for exclusions. Aggregate densities using summed compatible numerators divided by summed denominators, rather than unweighted averages of unequal tissue areas. Do not sum overlapping sections as independent biological counts. Reconstruct pooled nuclear variability from cell-level data or sufficient statistics; averaging slide coefficients of variation is not a pooled coefficient. Keep all slides from each patient in one partition and resample patients, never individual slides, for uncertainty estimates.

4. **Fit clinical-adjusted models without leakage.**
   Freeze the baseline covariates, stage coding, cancer strata, and endpoint before fitting. Use age, sex where estimable, and stage as the starting baseline; justify additional covariates from the study context. Fit clinical-only, clinical-plus-single-biomarker, and prespecified combined models on comparable patients. Learn imputation, scaling, feature selection, cutoffs, and tuning within training folds only. Prefer continuous effects; disclose transformations and their effect units. Check event sufficiency, convergence, collinearity, influential observations, nonlinear effects, and proportional hazards; report non-estimable models rather than forcing coefficients. Any penalization or alternative survival model is a declared extension.

5. **Evaluate survival performance and incremental value.**
   Report hazard ratios, uncertainty intervals, analysis sample sizes, and event counts. Use nested likelihood-ratio comparisons only where model fitting and assumptions permit; distinguish association tests from out-of-sample prediction. For predictive claims, evaluate held-out concordance, censoring-adjusted time-dependent discrimination, Brier score, and calibration at prespecified supported horizons. Document the censoring estimator and its fitting population; avoid horizons with inadequate follow-up or unstable censoring weights. Compare clinical and extended models using the same held-out patients and paired patient-level uncertainty estimates. Kaplan–Meier displays require numbers at risk and frozen group definitions; visually separated curves alone do not establish predictive utility.

6. **Control multiplicity and combination selection.**
   Register the testing family across biomarkers, cancer types, endpoints, and combinations before testing. Retain raw p-values alongside a declared adjustment, such as Benjamini–Hochberg false-discovery control for exploratory families or an appropriate family-wise procedure for confirmatory claims. Separate exact reproduction of unadjusted source tests from corrected analyses. Treat outcome-chosen cutoffs, favorable subgroups, and selected biomarker pairs as exploratory; evaluate the entire selection process inside nested resampling and validate a frozen choice independently. Report negative and directionally discordant findings, not only significant associations.

7. **Separate orthogonal support from independent validation.**
   Prespecify biologically motivated molecular comparators, match samples carefully, and analyze correlations with uncertainty and multiplicity control. Correlations in the same patients support biological interpretation but do not provide independent prognostic validation. Freeze feature definitions, preprocessing, coefficients, and thresholds before testing a separate institution, time period, or cohort; audit patient overlap and known model-development overlap. Describe scanner, staining, stage, treatment, and population shifts. Report discrimination and calibration externally; label any recalibration as an adaptation and assess it separately. If no independent cohort exists, state that external validation remains outstanding.

8. **Deliver a bounded, reproducible research result.**
   Within 15 minutes, use supplied feature tables to produce an auditable analysis or a clearly marked readiness/blocker report. Whole-slide inference, cohort acquisition, and full external validation may exceed this budget; do not imply their completion. Record data versions, extraction system version, source version, software versions, seeds, partition identifiers, model formulas, and deviations. Check unique patient rows, nonnegative durations, valid event codes, finite biomarkers, positive denominators, disjoint partitions, and reconciliation of exclusions before calling an analysis complete. Clinical-use claims require evidence beyond this workflow.

9. **Apply the PUMA challenge case study to spatial immune-cell biomarkers in advanced melanoma.**
   Predefine clinical endpoints and how to aggregate spatial measurements across regions and slides into one value per biomarker per patient. Adjust for available clinical covariates and control multiple testing across immune-cell subsets, spatial measures, and endpoints. Repeat the analysis after varying cell labels and segmentation boundaries within plausible error ranges. Report how effect estimates change. A prognostic association observed only in patients receiving immune checkpoint inhibitors cannot establish treatment-specific predictive value. To assess differential benefit, test a treatment-by-biomarker interaction using an appropriate comparator group.

## Inputs / Outputs

**Inputs**

- Slide feature table: patient, specimen and slide identifiers; cancer type; feature values or raw counts/areas; units; QC flags; acquisition and extraction provenance.
- Clinical table: age, sex, stage and staging system, specimen/treatment timing, endpoint duration, event indicator, time origin, and follow-up provenance.
- Analysis specification: primary endpoint, eligible cohorts, slide handling, clinical baseline, test families, evaluation horizons, and split strategy.
- Optional molecular measurements and independent validation cohort with compatible feature and endpoint definitions.
- Versioned source paper and supplements; code availability does not imply access to the proprietary extraction system.

**Outputs**

- Source-method ledger and explicit separation of reproduction choices from extensions.
- Cohort/exclusion flow, QC and missingness summaries, and one-row-per-patient analytic table with slide lineage.
- Model and result tables containing cancer type, endpoint, biomarker/model, patient/event counts, effect units, hazard ratios, confidence intervals, raw p-values, adjusted values, diagnostics, and estimability status.
- Held-out performance and calibration report where supported, with uncertainty and comparison against the clinical baseline.
- Independent-validation status, molecular-support summary when available, limitations, and a reproducibility manifest.
- Completion status: `analysis_complete`, `partial`, or `blocked`, with completed checks, missing prerequisites, and the next executable step. A readiness report is a valid bounded deliverable, not a completed prognostic validation.

## References

- [Towards Standardizing H&E Biomarkers with AI: A Pan-Cancer Validation of Prognostic Value in TCGA with HETA — arXiv:2612.11642v1](http://arxiv.org/abs/2612.11642v1). Source finding and research motivation.
- [Versioned full text and methodological appendices](https://arxiv.org/html/2612.11642v1). Verify operational definitions and analysis choices before implementation.
- [HETA biomarker analysis repository](https://github.com/aignostics/heta-biomarkers). Repository linked by the paper; inspect availability, version, and dependencies before use.
- [PUMA challenge on spatial immune-cell distributions and clinical outcomes in advanced melanoma (PMID 42777602)](https://pubmed.ncbi.nlm.nih.gov/42777602/).
