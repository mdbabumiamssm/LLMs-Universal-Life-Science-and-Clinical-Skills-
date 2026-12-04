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
name: 'retrieval-based-single-cell-perturbation-benchmarking'
description: 'Reproduce retrieval-based single-cell perturbation prediction, audit response-bank leakage, and benchmark unseen perturbations and context transfer against mean and foundation-model baselines.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Retrieval-Based Single-Cell Perturbation Benchmarking

## Overview

Build a reproducible evaluation of retrieval and rescaling for single-cell perturbation prediction, using the documented Zo-1 operator when its implementation and specification are available. Audit the measured-response bank and use mean-sensitive comparisons to distinguish perturbation-specific learning from predict-the-mean degeneracy. Treat the supplied finding's superiority, parameter count, and CPU runtime as claims to reproduce, not established performance guarantees.

## When to Use This Skill

- Reproducing Zo-1 on unseen genetic perturbations or chemical conditions.
- Testing cross-context transfer or explicitly defined zero-shot cell-line prediction.
- Checking whether retrieval neighbors, controls, preprocessing, or pretrained models expose held-out responses.
- Comparing a small closed-form operator with mean predictors and released foundation-model baselines.
- Evaluating whether a reliability score supports useful abstention on unfamiliar queries.

## Core Capabilities

1. **Establish source fidelity and a bounded run.**
   Retrieve the versioned paper and linked repository; record the paper version, commit, configuration, dependencies, and dataset checksums. Inspect actual equations and runnable entry points before choosing commands. The abstract does not specify the kernel, fitting objective, regularization, rank selection, or decoder sufficiently to reconstruct them exactly. If sources or code are unavailable, report the missing specification and limit execution to data auditing and explicitly labeled generic baselines; never call an invented operator a Zo-1 reproduction.

   Use a 15-minute smoke-test mode with cached data, installed dependencies, a fixed seed, and a declared small subset. Allocate approximately three minutes to provenance and splits, four to auditing and fitting, five to prediction and evaluation, and three to reporting. Full benchmark replication is a separate run whose resources and duration must be estimated. On missing prerequisites or timeout, return a valid partial or blocked report with completed checks and pending work; do not count it as successful reproduction.

2. **Define the estimand and prepare aligned inputs.**
   Require an expression matrix with stable gene identifiers and cell metadata for perturbation, control status, context or cell line, biological replicate, batch, and, for chemicals, compound, dose, and exposure time. Record assay units, raw-count availability, QC rules, normalization, and how each treated group maps to controls. Preserve counts separately from transformed expression. Define a query as a perturbation-condition-context tuple and aggregate response means by biological replicate where supported.

   Fit gene selection, scaling, embeddings, and other learned preprocessing on training data only, then freeze them. Align gene order across every model and evaluator. Any protocol that uses unlabeled target controls must declare that access and grant it equally to eligible baselines. Test treatment outcomes remain evaluation-only.

3. **Build task-specific splits and audit retrieval leakage.**
   Write split assignments before constructing the response bank. Keep cells from the same experimental unit together and verify identifier and content duplicates across partitions. Use validation data for rank, regularization, kernel settings, and reliability calibration; freeze all choices before test evaluation.

   For unseen perturbations, exclude the held-out perturbation's measured responses from training and retrieval across every context; resolve gene aliases, guide identities, and compound aliases before checking overlap. For cross-context transfer, responses to the same perturbation in permitted source contexts may be legitimate, but the held-out target response must be absent. For zero-shot cell lines, exclude all target-line treated responses and distinguish strict zero-shot access from protocols allowing target controls. For held-out drug-dose conditions, report whether other doses of the same drug are allowed; condition holdout is not unseen-drug prediction.

   Audit the entire eligible response bank, not just selected neighbors. Include cached response embeddings, aggregated signatures, data-derived kernel features, donor or batch overlap, and possible pretraining exposure in the audit. Log each query's eligible bank, selected neighbor identifiers, weights, and exclusion reasons. Fail the affected task on prohibited response overlap; mark unverifiable foundation-model pretraining exposure as unknown rather than asserting a clean comparison.

4. **Reproduce retrieval and the documented reduced-rank operator.**
   Extract a specification sheet from the paper and code covering response centering, kernel inputs and normalization, operator objective and dimensions, closed-form solver, regularization, rank, intercepts, and application to a query context. Link each choice to an equation or code location and distinguish documented defaults from validation-selected settings. Apply the task-appropriate kernel only with information available at inference.

   Verify shapes, finite values, numerical conditioning, and the solver's objective or residual on a small training fixture. Use the released numerical method when possible; do not silently substitute a generic ridge or reduced-rank regression formula. Compare fixture predictions against the released implementation within a declared numerical tolerance. If only a specification-based implementation is possible, label it accordingly and record unresolved equivalence checks.

   Evaluate the response-mean path first. If cell-level generation is requested and documented components are available, add the recentred flow and count decoder. Check that flow recentering preserves the intended mean on its defined expression scale; separately test whether decoding or sampling changes the count-scale mean. Do not assume nonlinear decoding preserves it. Record retrieval-only and operator ablations, plus flow or decoder ablations when relevant.

5. **Run fair mean and foundation-model baselines.**
   Include a matched-control predictor with zero predicted change and a training-only mean-response predictor that adds the mean allowed training response to the query control mean. Document context-specific fallback rules and weighting over training conditions. Include an untransformed retrieval baseline to separate neighbor quality from the operator's contribution.

   Compare released foundation-model code or weights on identical queries, genes, preprocessing-compatible scales, controls, and evaluation rules. Separate zero-shot and few-shot settings and match labeled-response access where possible. Record pretraining resources and inference inputs. Mark unavailable or over-budget baselines as not run; do not replace matched evaluations with headline scores from a different split. Report both the common evaluable query set and each model's coverage and failures.

6. **Evaluate informative effects and uncertainty.**
   For query q, define observed change as delta_q = mean(treated_q) - mean(matched_control_q), and predicted change on the same scale with the same control reference. Report per-query Pearson correlation across genes between predicted and observed changes, alongside change-vector MSE or RMSE and absolute-expression metrics as secondary results. Correlation alone can hide magnitude errors and a shared average response; report improvement over both mean baselines on every query.

   Recover the paper's exact metric intended to remove predict-the-mean degeneracy, including reference mean, normalization, gene set, and aggregation rules, before claiming to reproduce it. If unavailable, label that metric unreproduced and provide explicitly named diagnostics instead: paired error reduction versus the training mean and correlation or error on residual changes after subtracting the same training-only mean response from both observed and predicted changes. These diagnostics are not asserted to be the paper's metric.

   Declare near-zero variance handling; report undefined correlations and their counts rather than silently dropping them or converting them to zero. Report all-gene results and any prespecified gene subsets separately. Test-derived differential-expression sets may be used only for a clearly labeled evaluation endpoint, never for tuning, retrieval, or fitting.

   Macro-average across queries so cell-rich conditions do not dominate. Report paired model differences, ties, failures, and uncertainty resampled at the independent perturbation, context, or biological-replicate level appropriate to the split; avoid treating individual cells as independent benchmark replicates. Retain per-query results so aggregate wins can be audited.

7. **Test reliability and report reproducibility limits.**
   Train or calibrate reliability using training and validation information only, then freeze its ranking and abstention thresholds. Report a coverage-performance curve, including full coverage and half coverage, with retained query identifiers and context composition. Compare with random selection at matched coverage; identify whether apparent gains arise from excluding a difficult context. Do not choose thresholds using test outcomes.

   Measure preprocessing, bank construction, operator fitting, retrieval, generation, and total runtime separately, with hardware, thread count, precision, peak memory, and warm-cache status. Compare the supplied six-second fitting claim only against a matched fitting scope; measure parameter count under an explicit counting rule. End with a claim ledger distinguishing reproduced, unsupported, not tested, and contradicted claims, and explain any protocol deviations.

## Inputs / Outputs

**Inputs**

- Local or authorized-access single-cell expression data and a metadata dictionary, with matched controls and replicate identifiers.
- Task definition, train/validation/test manifests, permitted source contexts, and rules governing target controls and retrieval access.
- Versioned Zo-1 paper and implementation, baseline configurations or checkpoints, and any known pretraining-data provenance.
- Seed, compute budget, execution mode, output location, and the evaluation gene universe.

**Outputs**

- A provenance and configuration manifest with source availability, versions, hashes, hardware, and exact invoked commands.
- A split and leakage audit, including prohibited overlaps, unknown provenance, and per-query retrieval membership and weights.
- Aligned predictions and per-query metrics with explicit units, control references, undefined-value flags, and baseline coverage.
- A benchmark summary with paired differences, uncertainty, mean-baseline diagnostics, optional ablations, and reliability coverage results.
- A timing and claim-reproduction report stating whether the run was a smoke test or full evaluation, what completed within budget, and what remains untested.

Accept a successful smoke test only when at least one declared task has a leakage-clean split, finite aligned predictions, both mean baselines, and interpretable per-query metrics. Missing biological replicates, unavailable foundation models, and unreproduced paper-specific metrics must remain visible limitations. A smoke test establishes workflow validity, not state-of-the-art performance.

## References

- [Retrieval, not pretraining: Zo-1 sets the state of the art in single-cell perturbation prediction, arXiv:2612.04139v1](http://arxiv.org/abs/2612.04139v1). Source finding supplied for this skill; performance and runtime statements are reproduction targets. The versioned paper could not be retrieved during authoring, so exact equations are intentionally deferred to source verification.
- [Zo-1 repository](https://github.com/Zo-Labs/zo-1). Implementation source linked by the finding; verify the pinned checkout contains the required code and configurations before claiming executable reproduction.
