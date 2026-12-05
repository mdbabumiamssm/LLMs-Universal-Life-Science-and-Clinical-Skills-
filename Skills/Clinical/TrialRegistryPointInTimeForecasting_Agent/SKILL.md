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
name: 'trial-registry-point-in-time-forecasting'
description: 'Reconstruct quarterly clinical trial registry snapshots and evaluate whether revision history improves forecasts of public completion or early-stopping reports without temporal leakage.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Trial Registry Point-in-Time Forecasting

## Overview

Reconstruct ClinicalTrials.gov records using only versions publicly available at each quarter end, then forecast subsequent public reports of completion or early stopping. Compare current registry fields and protocol text against the same inputs augmented with structured revision history, using trial-disjoint temporal evaluation and explicit censoring. Treat improvements reported in the source finding as motivation to test history, not as guaranteed performance on a new dataset.

## When to Use This Skill

- Build quarterly forecasting cohorts from registry revision archives.
- Audit trial progression models for retrospective information leakage.
- Compare static registry features with enrollment, status, or date revision features.
- Predict public completion, termination, or withdrawal reports over specified horizons.
- Evaluate whether recent updates alter the usefulness of historical features.

## Core Capabilities

1. **Define the forecasting contract.** Specify trial eligibility, quarter-end dates, data freeze, time zone, forecast horizons, and intended reporting endpoints before constructing features. Use 6, 12, 24, and 36 months when matching the source finding; document any alternatives. Predictions concern public registry reporting, not unobserved operational event dates or treatment efficacy.

2. **Ingest revision histories with provenance.** Retain trial identifier, version identifier, public posting date, retrieval date, source location, and raw record checksum. Normalize fields without discarding original values or missingness. Distinguish public posting from submission, study completion, and other dates inside the record. Deduplicate versions deterministically and flag missing archives or uncertain posting order; never substitute a current record for unavailable history.

3. **Reconstruct quarterly snapshots.** For each eligible trial and quarter end `t`, select the latest version with `posted_at <= t`. Use a documented inclusive cutoff and precision rule for date-only timestamps. Exclude trials without any version available by `t`; keep carried-forward records with an explicit age-of-last-update feature. Extract both structured fields and protocol text from that version, and retain its identifier for audit. Historical features may use only versions posted by `t`.

4. **Construct reporting-based outcomes.** Remove trial-quarters where the target completion or early-stopping report was already public by `t`, according to a predefined eligibility rule. For each horizon `h`, search subsequent posted versions in `(t, t+h]` for the first qualifying report: completed, or early stopping defined as terminated or withdrawn. Assign the first qualifying report to one of these two classes; assign neither only when the entire window is observable without a qualifying report. Specify rules for conflicting statuses, simultaneous reports, corrections, and reopening before evaluation. Do not backdate a label using a completion date entered retrospectively, or infer early stopping from suspension alone.

5. **Handle censoring and incomplete observation.** Record the last reliably observed archive date per trial. In a complete-window classification analysis, include only rows whose entire horizon is observable, applying that rule uniformly regardless of whether an event is seen early. Keep censored rows distinct from the neither class and report their counts by quarter, split, and horizon. If retaining partial follow-up, use an explicitly specified competing-risk or censoring-weighted method with its assumptions and diagnostics; do not silently mix its estimand with complete-window classification. Separate archive gaps from administrative censoring.

6. **Build controlled feature comparisons.** Define a static baseline using current fields and protocol text available at `t`. Augment it with revision counts, time since last change, enrollment deltas, status transitions, and changes to planned dates over prespecified lookback windows. Distinguish missing values, unchanged values, and unavailable earlier versions. Fit imputers, encoders, text transformations, feature selection, and calibration on the appropriate training or validation partitions only. Audit text encoders for possible exposure to future trial records and disclose unverifiable pretraining provenance. Keep eligibility, labels, rows, model family, and tuning budget comparable across feature sets.

7. **Enforce trial-disjoint temporal evaluation.** Assign every trial identifier wholly to training, validation, or test and assert that their intersections are empty. Use earlier periods for training and validation and later forecast quarters for testing, with exact dates recorded. At each simulated model-fit date, use only labels and follow-up ascertainable by that date; purge immature training windows that cross it. Tune and choose thresholds without test outcomes. If retraining across forecast dates, preserve trial separation and record each fit cutoff. Compare horizons on shared test years as well as their full eligible periods to distinguish horizon effects from calendar composition.

8. **Quantify performance without presuming benefit.** Produce three-class probabilities that are finite, nonnegative, and sum to one. Report multiclass Brier loss with its normalization stated, early-stopping average precision, class prevalence, and calibration. For a top-5% review workload, rank early-stopping risk separately within each quarter and prespecify rounding and tie handling; report selected counts and observed early-stopping proportion. Compare models on paired rows. State absolute loss differences and, when baseline loss is positive, relative loss reduction as `100 * (baseline_loss - history_loss) / baseline_loss`. Obtain paired confidence intervals by resampling whole trials with all their quarters, and disclose remaining calendar dependence. Report negative or null effects directly.

9. **Audit subgroups and reproducibility.** Prespecify strata such as enrollment revised within three months and no update for more than a year, calculated solely from versions available at `t`. Report subgroup sample sizes, event counts, and uncertainty without selecting only favorable results. Verify unique trial-quarter keys, valid feature timestamps, post-cutoff outcome timestamps, complete follow-up for neither labels, disjoint trial sets, and identical paired evaluation rows. Include an example with a future revision to demonstrate that it cannot alter an earlier snapshot, and an incompletely followed row to demonstrate that it cannot become a negative label.

10. **Deliver a bounded execution result.** With prepared local histories, target a validated pilot cohort, paired predictions, and an audit report within 15 minutes. Choose and record a manageable trial subset before inspecting outcomes if full processing would exceed that window. Distinguish pilot results from full-cohort estimates; do not claim the source study has been reproduced. If archives or computing resources are insufficient, return the input gaps, completed checks, and a reproducible continuation specification, clearly marking the analysis incomplete rather than fabricating metrics.

## Inputs / Outputs

**Inputs**

- Versioned registry records with stable trial identifiers, public posting dates, structured fields, and contemporaneous protocol text.
- Provenance and archive coverage metadata, including retrieval dates and data freeze.
- Cohort eligibility rules, forecast quarters, horizons, reporting-status mapping, and censoring policy.
- Trial partition assignments or a reproducible partition seed, temporal cutoffs, model configuration, and compute budget.

**Outputs**

- Snapshot table keyed by `(trial_id, quarter_end)`, including selected version, posting date, static features, historical features, and feature provenance.
- Label table keyed by `(trial_id, quarter_end, horizon_months)`, including reporting class, qualifying report date, observation endpoint, censoring flag, and exclusion reason where applicable.
- Split manifest documenting trial membership, fit dates, label-maturity rules, preprocessing boundaries, and source checksums.
- Paired out-of-sample probability tables and metric summaries by horizon, quarter, and prespecified subgroup, with sample counts and uncertainty.
- Audit report containing timestamp and split assertions, archive limitations, deviations from the forecasting contract, runtime, and pilot or full-analysis status.

Accept an analysis as valid only when temporal and partition invariants pass, censored rows are handled explicitly, and every reported comparison uses an identified common evaluation set. Missing prerequisites must produce an incomplete-status report, not a successful forecasting result.

## References

- Joonhyuk Cho, Chaoyi Zhao, and Andrew W. Lo. [Can Registry Revision Histories Improve Point-in-Time Forecasts of Clinical Trial Progression?](http://arxiv.org/abs/2612.06081v1), arXiv:2612.06081v1, December 3, 2026. Source finding supplied with this skill request; the implementation safeguards above are workflow recommendations, not claims about unprovided details of the paper.
