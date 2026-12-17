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
name: 'llm-judge-calibration-and-assurance'
description: 'Calibrate binary LLM judge ratings against representative human audits, propagate judge error into confidence intervals, and report whether corrected system performance supports an assurance claim.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# LLM Judge Calibration and Assurance

## Overview

A raw pass rate measures how often the judge says an output passes. Use human reference labels to estimate how often the system meets the rubric and how much uncertainty remains from both evaluation and calibration. Report selective review decisions separately from population performance.

## When to Use This Skill

- An evaluation relies on automated pass, failure, or attack-success labels.
- A reviewer needs to reproduce a metric, compare subgroups, or test a release threshold.
- A team wants to route some judgments to people while bounding average grading error.
- A healthcare evaluation needs clinical validation, escalation rules, or monitoring after a change.

## Core Capabilities

1. **Define the claim and freeze the rubric.** Specify the target population, time window, system version, sampling unit, denominator, and event coded as positive. Prespecify the threshold, favorable direction, confidence level, and critical subgroups before seeing results.

   - Give each criterion observable evidence requirements, passing and failing examples, boundary cases, and rules for omissions, refusals, abstentions, and parsing failures. Track each disposition and reconcile counts to the original population.
   - Pilot on separate cases, resolve ambiguity, and lock the prompt, rubric, parser, and aggregation rule. For ordinal grades or pairwise preferences, retain the original scale unless a binary mapping was justified and fixed in advance.

2. **Draw a representative human audit.** Sample randomly from the intended domain, covering both judge outcomes, routine cases, rare harms, languages, and sites. Plan sample size around desired precision in each human class and critical subgroup. Keep related outputs together by prompt, patient, or encounter and keep development data separate.

   - Record the sampling frame, seed, inclusion probabilities, stratum sizes, missing labels, and overlap with evaluation data. For unequal sampling, use inverse inclusion weights in cell totals and design-aware inference. Keep unweighted counts for inspection.
   - Keep targeted escalations separate from probability samples. If some target cases had no chance of review, narrow the claim or collect a new audit. A queue of disputed grades alone cannot establish population error rates.

3. **Measure disagreement before adjudication.** Have qualified reviewers independently label overlapping cases while blinded to judge predictions and model identity where feasible. Report human–human agreement first, then judge–human agreement on matched cases. Include raw agreement and a scale-appropriate statistic such as Cohen’s kappa for two binary raters or weighted kappa for ordered grades.

   Preserve individual labels and reasons. Resolve conflicts with an independent adjudicator or structured panel discussion. Count unresolved cases, examine plausible alternative labels, and flag conclusions that depend on their resolution. Treat the reference as fallible.

4. **Correct the binary rate.** Let `Y` denote the human reference and `J` the frozen judge. On the evaluation set, report `S` judge positives among `N` outputs and the raw rate `s = S/N`. On the calibration set, construct the following table.

   | Human reference | Judge positive | Judge negative | Total |
   | --- | ---: | ---: | ---: |
   | Positive | A | m1 − A | m1 |
   | Negative | B | m0 − B | m0 |

   Compute sensitivity `t = A/m1`, false-positive rate `f = B/m0`, and false-negative rate `1 − t`. Under stable class-conditional judge behavior, `s` estimates `f + (t − f)p`, where `p = P(Y = 1)`. Report the corrected estimate `p_hat = (s − f)/(t − f)` alongside `s`. Use corresponding weighted proportions for unequal designs.

   Overall agreement cannot identify both rates. With missing classes or missing cell counts, request the underlying labels and mark correction unavailable. If `t − f` is nonpositive or indistinguishable from zero, inspect polarity and calibration precision before making a claim. If the estimate falls outside [0, 1], show it as a diagnostic, investigate sampling variation and distribution shift, and withhold the decision pending resolution.

5. **Propagate uncertainty.** For independent evaluation and calibration samples with independent, equally weighted observations, adequate class counts, interior rates, and a well-separated denominator, use the approximate delta-method interval below. Here `gamma` is the two-sided error probability and `z` is the standard normal quantile.

   ```text
   V = [s(1-s)/N + p_hat² t(1-t)/m1 + (1-p_hat)² f(1-f)/m0] / (t-f)²
   SE = sqrt(V)
   [L, U] = p_hat ± z(1-gamma/2) × SE
   ```

   - Identify which variance term dominates when recommending more labels. Disclose any endpoint clipping. For sparse or boundary counts, use a justified interval such as profile likelihood under the binomial model or report insufficient precision.
   - For overlapping samples, resample shared units jointly, preserving audit membership. For independent samples, resample each separately. Reproduce strata, clusters, weights, and sampling stages in each replicate, then recompute all rates and the correction. Report the seed, replicate count, interval construction, and unstable replicates.
   - For a fixed batch judged in full, condition on its known raw rate and use the actual audit sampling design. State which population the interval covers. Sampling intervals do not account for systematic reference errors or unobserved groups.

6. **Check subgroups and decide.** Tabulate evaluation and audit counts, raw rates, class errors, corrected rates, intervals, and abstentions for each prespecified group. Investigate shifts by domain, model, and time. When errors vary, correct within supported strata and aggregate disjoint strata using target population shares. Recompute the aggregate in each replicate.

   Flag sparse groups as inconclusive. Adjust for multiple confirmatory comparisons or label exploratory findings. For a minimum performance claim require `L > threshold`, and for a maximum harm claim require `U < threshold`. Report an interval crossing or touching the threshold as inconclusive. Withhold assurance when required subgroup evidence or calibration assumptions fail.

7. **Route selective review with CARS when requested.** Use a separate certification design for a fixed batch. Train error predictors on development data using frozen model representations and out-of-fold grading errors. Screen on validation data. Before drawing the audit, freeze the candidate rankings, strict-to-loose thresholds, tie handling, audit size, mean loss limit `b`, and family-wise error budget `alpha`.

   - Rank grades by increasing predicted error. Define loss as absolute judge–human grade difference divided by the positive scale width. Draw one ordered simple random sample of source items without replacement for all tracks. Review every grade attached to each sampled item.
   - For each rule accepting `K > 0` grades across `P` source items, fix `D` as the maximum grades per item. For each sampled item use `X = sum(accepted grade losses)/D` and test the null that the batch mean of `X` is at least `bK/(PD)`.
   - Use the finite-population e-value in CARS equation 6 with predictable bets satisfying its bounds. With `M` tracks, require `e-value >= M/alpha`. Skip empty rules and stop each track at its first failed test. Select the passing rule with greatest batch coverage. If none passes or the design cannot be verified, issue no certificate and route the batch to people.
   - Review deferred grades. Report audit workload and unaudited acceptance separately. Under the frozen design, bounded losses, random draw, and valid bets, the probability over audits of certifying any rule exceeding `b` is at most `alpha`. This covers mean loss across all accepted grades including audited ones. It gives no individual, unaudited-only, subgroup, or future-batch guarantee.

8. **Apply MedJUDGE to healthcare evaluations.** Treat this scoping-review framework as proposed guidance requiring local validation. Classify intended use before applying validity, safety, and accountability checks. Selective acceptance never overrides clinical review requirements.

   - **Tier A** covers research or education without direct care impact. Use domain reviewers, document limitations, and follow institutional data controls.
   - **Tier B** covers indirect care support. Require specialist validation, human verification before clinical use, and drift monitoring.
   - **Tier C** covers direct influence on care decisions. Seek multisite subspecialty review, prospective workflow validation, clinician override, and continuous incident monitoring.
   - Match structured checks to explicit criteria and decompose complex reasoning into reviewable steps. Verify that reviewers and judges have the necessary authorized patient context and dated clinical guidance. Escalate missing context, critical omissions, and plausible harmful errors to clinicians.
   - Test for shared blind spots across model families, demographic disparities, order effects, and error propagation through filters and downstream decisions. Log overrides, monitor sentinel cases, and revalidate after model, rubric, guideline, or population changes. Keep identifiable records in approved systems.

9. **Reproduce the decision.** Reconstruct the table and interval from the recorded inputs. Verify that a perfect judge gives `p_hat = s` and that substituting the corrected estimate into the mixture equation recovers the raw rate. Record discrepancies, unsupported assumptions, and the next evidence needed.

## Inputs / Outputs

**Inputs** include the claim and decision rule, versioned system and judge settings, rubric, evaluation records, sampling design, human labels and adjudications, subgroup and cluster identifiers, and any clinical risk assessment. For CARS also supply frozen tracks, batch scores, ordered audit draws, and test settings.

**Output** is an assurance report with six reproducible elements.

| Element | Required evidence |
| --- | --- |
| Estimand | Event, population, unit, eligibility, system version, threshold and direction |
| Judge | Model snapshot, exact prompt, rubric, decoding, output schema, parser and aggregation |
| Calibration | Sampling manifest, reviewer qualifications, agreement, adjudication, counts, weights and class rates |
| Estimate | Evaluation counts, raw judge rate, correction formula, corrected system rate and subgroup results |
| Uncertainty | Confidence level, interval method, standard error where applicable, bounds, resampling details and decision |
| Scope | Assumptions, coverage gaps, sensitivity analyses, failure modes, monitoring and revalidation triggers |

Include data and analysis version identifiers, seeds, and any selective review or clinical audit records needed for authorized reproduction. If evidence is incomplete, return the available descriptive results, mark unsupported claims as **insufficient evidence**, and list the missing inputs.

## References

- [From Judge Scores to Assurance Evidence: Correcting and Reporting LLM-as-a-Judge Metrics](http://arxiv.org/abs/2612.25066v1) — equations 1–3 and the six-element reporting protocol.
- [Hidden Confidence: Certified LLM Judgment via Adaptive Representation Search](https://arxiv.org/abs/2612.24822) — CARS Algorithm 1, equation 6, and assumptions A1–A4.
- [A Scoping Review of LLM-as-a-Judge in Healthcare and the MedJUDGE Framework](https://arxiv.org/abs/2604.25933) — clinical risk tiers and the three pillars of evaluation.
