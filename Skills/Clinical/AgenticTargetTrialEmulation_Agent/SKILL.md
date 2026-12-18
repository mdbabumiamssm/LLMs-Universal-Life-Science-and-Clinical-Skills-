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
name: 'agentic-target-trial-emulation'
description: 'Turn a clinical treatment comparison and outcome into an investigator-reviewed target trial protocol, then run and validate a reproducible emulation on locally controlled real-world data.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Agentic Target Trial Emulation with Real-World Data

## Overview

Translate a clinical question into a hypothetical randomized trial and map each protocol decision to an executable rule for observational data. Align eligibility, treatment assignment, and follow-up to prevent avoidable time-related bias. Keep patient-level computations local and make each design choice, diagnostic, and limitation available for investigator review.

## When to Use This Skill

- Design a comparative effectiveness or safety study using registry, claims, or electronic health record data.
- Reconstruct a published treatment comparison and document where local data require a different design.
- Audit an existing emulation for immortal time bias, confounding, cohort attrition, or reproducibility before interpreting its estimates.

## Core Capabilities

1. **Specify the target trial.** Write the question as “Among [population] at [decision point], how would [outcome] by [horizon] differ under [strategy A] versus [strategy B]?” Build a protocol table with columns for the target trial, observational implementation, and unresolved differences.

   | Component | Decisions to record |
   | --- | --- |
   | Eligibility | Clinical criteria, setting, calendar period, prior observation, washout, and repeat eligibility |
   | Strategies | Initiation, timing, duration, switching, discontinuation, and allowed co-interventions in each arm |
   | Assignment | Hypothetical randomization and the observed evidence used to assign each strategy |
   | Follow-up | Time zero, horizon, loss to follow-up, and administrative end date |
   | Outcomes | Event definition, ascertainment window, same-day ordering, and competing events |
   | Estimand | Target population, strategy contrast, outcome scale, direction, horizon, and handling of deviations |
   | Analysis | Adjustment set, estimator, missing data method, uncertainty calculation, and sensitivity analyses |

2. **Align time zero.** Use the same clinical decision point in both arms. Establish eligibility from information available by that point, assign strategies then, and start counting outcomes immediately. Never require future survival, treatment completion, or a later visit for cohort entry.

   If initiation is allowed during a grace period, do not classify patients at baseline by what they eventually receive. When appropriate, create a copy for each compatible strategy at time zero, censor each copy on deviation, and weight for informative censoring. Test that a death before initiation counts in every strategy still compatible at death when mortality is the outcome.

3. **Define the causal contrast and assumptions.** Distinguish the effect of initiating treatment regardless of subsequent switching from the effect of adhering to a sustained strategy. For a risk difference, specify risk under A minus risk under B at the chosen horizon and report it in percentage points.

   Justify consistency, conditional exchangeability, positivity, and assumptions about censoring. List common causes of treatment and outcome, their measurement times, proxies, and important unmeasured factors. Avoid adjusting for mediators or colliders in the baseline adjustment set. If prior treatment affects later confounders, justify a longitudinal method such as the parametric g-formula or inverse probability weighting.

4. **Make the protocol executable.** Map each rule to local tables, fields, code lists, units, date windows, and missing-value handling. Generate parameterized cohort and analysis code. Flag missing dates, ambiguous exposure records, and unsupported outcome definitions. If the data cannot distinguish strategies or establish event order, return the gap for review before fitting a model.

   Obtain investigator approval of the design, assumptions, mappings, and prespecified analyses before estimating effects. Record the protocol version, decisions, rationale, and outstanding questions. Reopen affected decisions when the protocol changes.

5. **Validate the cohort locally.** Test boundary dates, duplicate records, baseline covariate timing, and follow-up intervals. Reconcile counts before and after each exclusion with the number removed. Report unique people separately from repeated entries or strategy copies. Show arm sizes, missingness, events, and censoring by reason. Resolve discrepancies and have the investigator review attrition before proceeding.

6. **Estimate and reproduce the comparison.** Check treatment overlap and baseline balance before and after adjustment. For weighting, inspect extreme weights and effective sample size. If an arm has no support in a relevant subgroup, document the gap and seek review before changing the target population.

   Estimate arm-specific outcomes and the prespecified contrast with uncertainty intervals. Account for repeated observations or copies of the same person in the variance calculation. Record the data snapshot, code and dependency versions, parameters, seeds, and run command. Rerun from the same inputs and reconcile cohort counts, event totals, and estimates within a stated numerical tolerance.

7. **Review robustness before interpretation.** Compare the primary analysis with prespecified alternatives addressing plausible sources of bias, such as exposure misclassification, unmeasured disease severity, missing values, or informative loss to follow-up. Show which assumption each analysis tests, how estimates and intervals change, and whether the estimand changes. Label post hoc analyses separately.

   Require documented investigator review of design decisions, cohort attrition, sensitivity results, and limitations before interpreting any estimate. While review is pending, provide descriptive results and open questions only. After review, identify the study as observational, state which assumptions support a causal interpretation, and explain remaining uncertainty and limits on generalizability.

## Inputs / Outputs

**Inputs**

- Treatment strategies, outcome of interest, clinical population, decision point, and follow-up horizon. Mark proposed choices for investigator review when details are missing.
- For execution, an authorized local data source, data dictionary, coding conventions, observation dates, and applicable disclosure rules.

**Outputs**

- A versioned target trial and emulation table, executable local analysis code, and investigator decision log.
- For completed runs, a reconciled cohort flow, diagnostics, primary and sensitivity estimates with uncertainty, reproducibility checks, and a limitations summary with review status.
- If execution is blocked, return the draft protocol, specific blockers, and unrun checks. Never infer results or approval.

Keep records, identifiers, patient-level logs, and intermediate datasets inside the authorized local environment. Use web access only for public references. Share only permitted aggregates after applying local disclosure controls.

## References

- [TrialCopilot: An agentic AI system for target trial emulation using real-world data](http://arxiv.org/abs/2612.27064v1)
- [Using Big Data to Emulate a Target Trial When a Randomized Trial Is Not Available](https://pubmed.ncbi.nlm.nih.gov/26994063/)
- [Specifying a target trial prevents immortal time bias and other self-inflicted injuries in observational analyses](https://pubmed.ncbi.nlm.nih.gov/27237061/)
- [Transparent Reporting of Observational Studies Emulating a Target Trial—The TARGET Statement](https://pubmed.ncbi.nlm.nih.gov/40899949/)
