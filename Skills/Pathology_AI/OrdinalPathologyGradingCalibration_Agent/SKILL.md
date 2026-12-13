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
name: 'ordinal-pathology-grading-calibration'
description: 'Fit ordinal Gaussian processes to pathology foundation model embeddings or scores and evaluate Gleason grade agreement, uncertainty, and probability calibration across patient-separated cohorts.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Ordinal Pathology Grading and Calibration

## Overview

Use an ordinal Gaussian process to convert pathology embeddings or severity scores into probabilities over ordered grades. A model can rank cases correctly while overstating the chance of a high grade, so evaluate ordering, grade errors, and probability calibration separately. Use the results for research evaluation and model comparison.

## When to Use This Skill

- Predict Gleason patterns, Grade Groups, or another explicitly ordered pathology endpoint from precomputed features.
- Compare how well foundation model representations preserve grade order.
- Investigate overconfident predictions, systematic undergrading, or errors spanning several grades.
- Check whether a frozen grading model remains calibrated in an independent cohort.

## Core Capabilities

1. **Define the grading task.** Choose one prediction unit and one ordered label vocabulary. Keep tissue patterns, composite Gleason scores, and Grade Groups distinct. Record the reference reading or adjudication procedure, handling of benign tissue, and exclusion rules. Map the ordered categories to consecutive ranks from 1 to K. Require an explicit mapping for ambiguous labels.

2. **Separate patients before fitting.** Assign all material from each patient to one partition across sites and cohorts. Check for duplicate specimens and patient overlap. Reserve independent calibration and test patients, and tune within training data using patient-grouped folds. Fit scaling, dimensionality reduction, learned pooling, and supervised score generation within each training fold. Aggregate predictions at the reference label's unit before scoring. Withhold claims of independent validation if patient separation cannot be verified.

3. **Assess rankability.** For a scalar severity score, fix its direction on training data and compute held-out concordance over pairs with different grades, giving tied scores half credit. For embeddings, use a common cross-validated linear scoring model across encoders and label the result as a measure of that model's ranking performance. Keep cohort-level concordance separate from individual case scores.

4. **Fit the ordinal model.** Place a Gaussian process prior on latent severity f(x). For an ordinal probit model, set P(Y ≤ k | f) = Φ(b_k − f), where Φ is the standard normal CDF. Learn strictly increasing cutpoints using positive increments, with endpoints at negative and positive infinity. Integrate over the predictive distribution of f and difference adjacent cumulative probabilities to obtain grade probabilities. Record the kernel, inference method, convergence checks, and any sparse approximation. Compare with a multiclass baseline on identical features and splits.

5. **Calibrate grade probabilities.** On calibration patients only, optionally fit a shared positive temperature T by minimizing negative log likelihood for probabilities proportional to p_k^(1/T). Freeze T before evaluation. Reject nonfinite or negative probabilities, rows that fail to sum to one within numerical tolerance, and decreasing cumulative probabilities. Retain both original and recalibrated predictions.

6. **Measure agreement and error distance.** Prespecify the hard prediction rule, such as the lowest rank with cumulative probability at least 0.5 for absolute error. Report a confusion matrix with true grades in rows, quadratic weighted kappa using disagreement weights ((i − j)/(K − 1))², mean absolute rank error, and separate undergrading and overgrading rates. Show counts by signed distance (predicted minus reference rank) and grade support. Flag undefined statistics and explain why.

7. **Check calibration and uncertainty.** At each cutpoint k below K, compare predicted P(Y ≤ k) with observed frequencies in prespecified bins and show bin counts. Compute the normalized ranked probability score by averaging squared differences between cumulative probabilities and indicators of Y ≤ k over cutpoints and cases. Compare results before and after calibration. Examine error by predictive entropy and estimate confidence intervals by resampling whole patients, pairing resamples across models.

8. **Evaluate external cohorts.** Freeze preprocessing, model parameters, cutpoints, calibration, and decision rules. Verify label compatibility and report grade mix, missing grades, agreement, distance errors, and calibration separately for each cohort. If local recalibration is requested, reserve separate local calibration patients and report the adapted analysis alongside the frozen evaluation.

## Inputs / Outputs

**Inputs**

- A de-identified table linking patient, specimen, prediction unit, cohort, and reference grade, with an ordered grade dictionary and any predefined splits.
- Aligned foundation model embeddings or scalar scores, encoder version, score direction, and aggregation method. For evaluation alone, supply held-out grade probabilities in the declared order and their training provenance.
- Optional external cohort data, site identifiers, reader labels, and prespecified decision thresholds.

**Outputs**

- A split audit with patient and unit counts, exclusions, overlap checks, label mapping, and grade distributions.
- A prediction table with unit identifier, cohort, reference rank, probabilities by grade, predicted rank, signed error, and predictive entropy.
- A cohort comparison with uncertainty intervals, confusion matrices, calibration tables, model settings, random seeds, and limitations. Mark unavailable analyses explicitly. If only hard grades are supplied, restrict evaluation to agreement and distance errors.

## References

- [Ordinal Gaussian Processes for Gleason grading: Enhancing performance and calibration across foundation model rankability scores](https://pubmed.ncbi.nlm.nih.gov/42976733/). *Computer Methods and Programs in Biomedicine*, 2027, 289, 109700.
