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
name: 'cross-cancer-organoid-drug-response-modeling'
description: 'Compare unimodal and multimodal models of drug sensitivity in patient-derived organoids using donor-separated validation and held-out cancer types for research.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Cross-Cancer Organoid Drug Response Modeling

## Overview

Use this workflow to test whether combining molecular data improves prediction of drug response in patient-derived organoids. Evaluate new donors and unseen cancer types separately to distinguish performance within represented cancers from transfer across cancers. Interpret predictions only as research estimates of in vitro response and never use them to recommend treatment or infer patient benefit.

## When to Use This Skill

- Link organoid drug screens to donor metadata and one or more molecular profiles.
- Compare individual modalities, such as gene expression and somatic variants, with a joint model.
- Test whether a model trained on other cancers generalizes to a held-out cancer type.
- Investigate whether assay conditions, missing profiles, or repeated donor samples explain apparent predictive gains.

## Core Capabilities

1. **Reconcile samples and compounds.** Map study-specific identifiers to stable donor, specimen, organoid line, passage, and compound identifiers. Align cancer labels and molecular feature identifiers across studies. Check join cardinality and record unmatched or ambiguous rows. Exclude unresolved donor identities from evaluation.

2. **Define a comparable response.** Choose one endpoint and state which direction means greater sensitivity. Harmonize concentration units, exposure duration, readout, and control normalization. For area under the viability curve, use a common dose range and concentration scale. Flag half-maximal inhibitory concentrations outside the tested range as censored. Analyze incompatible assays separately.

3. **Build the analysis table.** Match pretreatment features to the assayed line and passage. Summarize technical replicates within each line, passage, drug, and compatible assay condition using a prespecified rule. Retain replicate counts and dispersion. Distinguish unmeasured features from measured zeros and untested pairs from resistance.

4. **Separate donors before fitting.** For evaluation within represented cancers, assign whole donors to outer folds, balancing cancer types where feasible. Keep every specimen, line, passage, replicate, and drug measurement from each donor together. Verify zero donor overlap at every split. Tune models in donor-grouped inner folds and fit imputation, scaling, feature selection, and batch correction only on each training partition.

5. **Compare models on matched observations.** Start with a per-drug training median for continuous responses. Fit a regularized model for each modality and a joint model using concatenated features or separate neural encoders with a shared prediction layer. Use the same folds, eligible pairs, drug information, and tuning budget. Report the coverage lost when requiring all modalities and evaluate any missing-modality strategy separately.

6. **Test cross-cancer transfer.** Hold out one cancer type at a time and remove all its donors from training and tuning, including their samples from other cancers. Freeze the pipeline before scoring the target cancer. Evaluate drugs observed in both source and target under comparable assays. List unsupported drugs separately and mark transfer unevaluable when no comparable pairs remain.

7. **Check assay confounding.** Tabulate cancer type and drug coverage by site, platform, batch, exposure duration, and modality availability. Compare against a model using only drug identity and assay metadata. Where feasible, repeat evaluation within a common protocol or with a site held out, preserving donor separation. If a cancer occurs only under a unique protocol, report that the design cannot separate cancer and protocol effects.

8. **Quantify performance and uncertainty.** For continuous endpoints, report mean absolute error and Spearman rank correlation by drug and cancer, with donor and pair counts. Mark correlations undefined for constant values or insufficient observations. Compute paired bootstrap intervals for differences between models by resampling held-out donors with all their observations together. State the confidence level, flag sparse groups, and distinguish uncertainty in performance from uncertainty in individual predictions.

## Inputs / Outputs

**Inputs**

- A de-identified donor and organoid manifest with cancer type, specimen, line, passage, study, and assay identifiers.
- Molecular feature tables keyed to organoid samples, with feature definitions, measurement timing, preprocessing history, and missingness indicators.
- Drug response records with compound identifiers, concentrations and units, replicate and control information, assay conditions, and raw readouts or documented endpoints.

**Outputs**

- A harmonized analysis table, identifier crosswalk, and audit of exclusions, replicate variability, censoring, and modality coverage.
- A reproducible split manifest with donor overlap checks, held-out cancers, model settings, preprocessing steps, and random seeds.
- Held-out predictions linked to observed responses, model, fold, drug, and cancer type, labeled for research use only.
- A comparison of baseline, unimodal, and multimodal results with uncertainty intervals, assay sensitivity analyses, and limits on transfer. If data prevent a valid comparison, report the missing evidence and withhold that comparison.

## References

- [Cross-cancer drug sensitivity prediction in patient-derived organoids via multi-modal deep learning](https://pubmed.ncbi.nlm.nih.gov/43219712/). *iScience*. PMID 43219712.
