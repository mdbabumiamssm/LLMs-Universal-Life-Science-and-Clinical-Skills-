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
name: 'tabular-missingness-shift-audit'
description: 'Audit TabPFN and other tabular classifiers for missingness signals that weaken or reverse across sites or periods using controlled masks, imputation comparisons and held-out calibration checks.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Missingness Shift Auditing for Tabular Foundation Models

## Overview

A model can learn that an unrecorded measurement predicts an outcome even when the association comes from a local recording practice. Use this TabVeto-inspired audit to test how binary classifiers respond when that practice changes and to measure discrimination and calibration on untouched sites and periods. Keep controlled stress tests separate from evidence about performance in the intended population.

## When to Use This Skill

- Transfer a tabular model to a new hospital, cohort, form or time period.
- Investigate a change in predictions after a change in ordering, recording or data extraction.
- Check whether imputation or explicit missingness indicators preserve a shortcut learned from blanks.
- Review a proposed correction for harm where recording practices remain stable.

## Core Capabilities

1. **Lock the evaluation design.** Define the prediction time, outcome horizon, positive class and eligible features. Exclude information recorded after prediction. Reserve entire sites and, separately, later periods for testing. Keep individuals disjoint across splits and allow training outcomes to mature before the time cutoff. Use source-only validation to select features, tune models and fit any calibrator. Predeclare the reference model, minimum support, acceptable losses and calibration limits before inspecting test outcomes.

2. **Profile the recording process.** Map documented null codes before imputation. Separate structural ineligibility from eligible but unrecorded measurements. For each eligible feature, set `M = 1` for a blank and `M = 0` for a recorded value. By site and period, report denominators, blank rates, blanks per row, common co-missing features and newly missing fields. With labels, report prevalence and the signed gap `d = P(M=1 | Y=1) − P(M=1 | Y=0)`. Flag sign changes and show class counts and uncertainty. A stable overall rate can conceal a reversal.

3. **Construct paired stress tests.** Choose fields using source data. For a separate synthetic experiment, start with rows observed on the selected fields, disclose exclusions and leave the natural holdouts intact. Inject a source association in training, then keep each fitted model fixed across test scenarios. For each field, use the following design.

   - Choose a fixed marginal blank rate `q` and a feasible signed source gap `d₀`. On the same test rows, simulate preservation, attenuation, independence and reversal with gaps `d₀`, `d₀/2`, `0` and `−d₀`. Test newly missing fields separately by introducing blanks in a field complete during training.
   - With positive fraction `π` in the relevant split, draw blanks with probabilities `q + (1 − π)d` for positives and `q − πd` for negatives. This holds the expected overall rate at `q`. Reduce the common gap magnitude if any probability falls outside [0, 1]. Avoid clipping individual probabilities.
   - Reuse seeded uniform draws across scenarios and identical masks across methods. Repeat across seeds and report achieved rates and gaps. Confine test labels to the offline mask generator and scoring. Never pass them to fitting, correction selection or prediction.

4. **Compare what the models learn.** Fit the native missing-value model, a mask-only classifier using the original binary indicators, and the same base classifier with training medians for numeric fields and modes for categorical fields, both with and without indicators. Include a comparator restricted to prespecified consistently recorded features where available. Use identical splits and comparable tuning budgets. Score the source-trained mask model with its original class orientation even if its AUROC falls below chance. Check whether imputed values still reveal which cells were blank.

5. **Measure transport and correction costs.** Report AUROC, Brier score, calibration intercept and slope, and observed versus predicted risk by fixed probability bins for each method, scenario, site and period. Show paired changes against the native model on the same rows and against the preserved association in simulations. Estimate uncertainty by resampling individuals together with all their records, keeping method comparisons paired. Report mask-seed variation separately. Mark undefined estimates and sparse strata explicitly. Check whether a proposed correction degrades stable settings before recommending further evaluation.

6. **Escalate failures and uncertainty.** Apply the following rules to each prespecified holdout. Report the worst affected site or period alongside any pooled summary.

   - **Escalate for model and data review** if held-out AUROC falls below chance, discrimination loss or Brier increase exceeds its agreed tolerance, or calibration leaves its agreed range. Identify affected fields and check recording changes with the data owner before retesting on fresh holdouts.
   - **Flag sensitivity** if a controlled reversal breaches a tolerance or a source-trained mask predictor reverses direction. Investigate whether the full model shares the failure. A mask-only reversal alone cannot establish harm to the full model.
   - **Mark inconclusive** if support is insufficient, uncertainty spans an acceptance boundary or tolerances are missing. With unlabeled targets, report observable mask drift only and request representative labeled follow-up. Do not infer a label-association reversal from marginal drift.
   - **Report limits met** only for adequately supported comparisons within all prespecified bounds. Controlled results establish sensitivity under the simulated mechanism. Retrospective holdouts describe the sampled settings. Neither alone establishes clinical safety or utility.

## Inputs / Outputs

- **Inputs** — A feature table with missing-value codes and eligibility rules, prediction timestamps, site and person identifiers, binary outcomes and their observation windows, model configuration, split definitions, seeds and agreed evaluation limits. Record missing inputs and the checks they prevent.
- **Outputs** — Return an aggregate missingness profile, a split and simulation record, a paired performance table with uncertainty, and a decision for each holdout with reasons and follow-up actions. Label synthetic and observed results separately. Include model versions, exclusions, unavailable metrics and any comparisons unfinished within the time budget.

## References

- [TabVeto: Overruling Missing Values That Switch Sides in TabPFN](http://arxiv.org/abs/2612.46917v1)
