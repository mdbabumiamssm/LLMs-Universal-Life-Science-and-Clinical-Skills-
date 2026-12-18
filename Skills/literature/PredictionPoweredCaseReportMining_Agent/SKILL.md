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
name: 'prediction-powered-case-report-mining'
description: 'Estimate how often a finding appears in published biomedical case reports using representative expert labels and prediction-powered inference to correct LLM bias and quantify uncertainty.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Prediction-Powered Biomedical Case Report Mining

## Overview

Estimate the proportion of eligible published case reports that document a prespecified finding. Prediction-powered inference (PPI) uses expert review of a representative sample to estimate the error in the average LLM prediction and correct the corpus estimate. Publication and reporting biases remain, so the result cannot establish population incidence, patient risk, or causality.

## When to Use This Skill

- Estimate how often reports describe a rare presentation, symptom, treatment, or adverse event.
- Measure how often a report documents both an exposure and an outcome in the same patient.
- Audit a count based on LLM annotations when only a subset of reports can receive expert review.
- Assess whether model predictions improve precision over expert review alone.

## Core Capabilities

1. **Define the target and denominator.** Freeze the search sources, query, dates, languages, eligibility rules, and corpus version. Deduplicate publications and link overlapping case descriptions. Use one row per eligible report unless the question explicitly specifies another unit.

   Write a binary rubric before scoring. For example, count a report once if it explicitly describes rash after drug exposure in at least one patient. Exclude negated symptoms, background discussion, and events in a different patient. Specify how to handle uncertain timing, missing text, and multiple patients. For a documentation target, a zero means the report lacks qualifying evidence.

2. **Obtain representative expert labels.** Select a simple random sample from the entire eligible frame or prespecify strata and draw randomly within each. Give screen-negative and low-scoring reports a chance of selection. Record the seed, selection probabilities, stratum sizes, and review completion. Plan the review budget around desired precision and pilot residual variability.

   Have experts apply the same rubric while blinded to predictions. Record supporting passages and adjudicate disagreements. Keep unreadable or unresolved reports distinct from negatives. If expert labels are unavailable, return a sampling plan and review form and defer the corrected estimate.

3. **Generate out-of-sample predictions.** Freeze the model, prompt, scoring rule, and text preprocessing. Score every eligible report, including those experts review. Retain the raw score, evidence location, and failure status. Resolve missing scores before computing means. A retrieval screen may prioritize review but must preserve the declared denominator.

   - With an independently fitted calibrator or a prespecified raw score, apply the same fixed predictor throughout.
   - When calibration uses the correction labels, split reviewed reports into balanced folds, keeping related reports together. For each fold, fit all label-dependent steps on the other folds. For Platt scaling, regress the binary label on the log-odds of the clipped raw probability and record the clipping bounds.
   - Save one held-out prediction per reviewed report. For each unreviewed report, average the predictions from the fold models. Audit training and held-out IDs for overlap. If a training fold lacks a class or calibration fails, use a prespecified fixed score throughout or obtain more labels.

4. **Check sampling and model error.** Compare reviewed reports with the target frame by year, source, language, screening status, and raw score band. Tabulate eligible, selected, completed, and positive counts by stratum. Inspect weight extremes, missing reviews, and strata without labels.

   Compute the difference between the target and reviewed mean scores, accounting for sampling weights. Inspect the mean expert-minus-model residual by stratum and fold. A small score gap cannot establish that mean residuals transfer. If selection or nonresponse leaves important groups unrepresented, seek a probability sample or explicitly restrict the target before claiming coverage.

5. **Correct the rate using the sampling design.** Let `L` contain `n` expert-reviewed reports. For each reviewed report compute `r = y - p`, where `y` is the expert label and `p` is its out-of-sample prediction. Positive mean residuals increase the estimate. Use sample variances with the usual degrees-of-freedom correction.

   - **Fixed corpus.** When `L` is a simple random sample without replacement from a fixed frame `F` of size `M` and scores were fixed independently of the review labels, use `estimate = mean_F(p) + mean_L(r)` and `SE² = (1 - n/M) × var_L(r) / n`. Include reviewed reports in the frame mean. If every report was reviewed, return the observed expert proportion.
   - **Independent samples.** For independent labeled and unlabeled samples from the same distribution of published reports, let `U` contain `N` unlabeled reports. Use `estimate = mean_U(p) + mean_L(r)`. With fixed predictions, use `SE² = var_U(p)/N + var_L(r)/n`.
   - **Cross-fitted calibration with independent samples.** Use the independent-sample point estimate with fold-averaged scores on `U` and held-out residuals on `L`. Follow the Cross-PPI variance procedure in Section 6 of the third reference. Refit the calibrator on repeated bootstrap samples of the fold training size. Estimate the first variance from per-report bootstrap-average scores on `U` and the second from pooled out-of-bag residuals on `L`. Retain denominators `N` and `n`. The number of refits does not increase the expert sample size.
   - **Other designs.** For independent stratified random samples with fixed scores, combine stratum estimates using known frame shares and sum their variances weighted by squared shares. Use design-specific inference for cluster sampling, unequal probabilities, or overlapping samples. For a fixed corpus with reused calibration labels, use a validated finite-population method or revert to independently fixed scores for inference.

6. **Construct and check the interval.** Prespecify the confidence level `1 - alpha`. When the normal approximation is credible, form `estimate ± z(1 - alpha/2) × SE` using the standard normal quantile and intersect the interval with `[0, 1]`. Retain the unrounded estimate and flag out-of-range values or an empty intersection for investigation.

   State that coverage is asymptotic and depends on representative sampling, appropriate variance estimation, and stable fits for Cross-PPI. With sparse events, degenerate residuals, or unstable fits, use a justified design-specific interval or report that uncertainty remains unresolved. Never derive the corrected interval from a binomial count of model positives.

7. **Test sensitivity and report results.** Compare the uncorrected prediction mean, the design-adjusted expert-only proportion and interval, and the PPI estimate and interval on the same target. Report the signed correction in percentage points and compare interval widths.

   Repeat the analysis with prespecified raw versus calibrated scores, alternative fold assignments, and plausible resolutions of ambiguous labels. Where sampling imbalance is evident, compare weighted and unweighted results and identify influential strata. Show how each change affects the estimate and interval. Estimate empirical coverage only in repeated samples with known truth.

## Inputs / Outputs

**Inputs**

- Eligible report IDs, text or accessible evidence, source metadata, duplicate or patient group IDs, and a versioned extraction rubric.
- Expert labels linked by report ID, selection design and review status, or a review budget for planning.
- Raw model scores or a reproducible scoring configuration, calibration provenance, random seed, and confidence level.

**Outputs**

- A results table with one row per target, the corpus definition, denominator, reviewed and positive counts, prediction mean, expert-only rate, signed correction, corrected rate, confidence interval, and method.
- An audit table linking IDs to sampling probabilities, review outcomes, folds, predictions, and residuals, plus sampling diagnostics and sensitivity results.
- A plain-language interpretation such as “An estimated [rate]% of [eligible published reports] documented [finding] during [publication period] ([level]% confidence interval [lower]% to [upper]%).” State the sampling assumptions and any limits on generalization.

## References

- [Prediction-Powered Corpus Mining: Coverage-Valid Statistics from Scarce Labels](http://arxiv.org/abs/2612.27149v1)
- [Prediction-Powered Inference](https://arxiv.org/abs/2301.09633), including Appendix B on finite populations.
- [Cross-Prediction-Powered Inference](https://arxiv.org/abs/2309.16598), including Section 6 on variance estimation.
