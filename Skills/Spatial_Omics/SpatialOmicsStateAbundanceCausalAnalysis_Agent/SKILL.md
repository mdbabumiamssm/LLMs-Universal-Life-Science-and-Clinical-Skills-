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
name: 'spatial-omics-state-abundance-causal-analysis'
description: 'Separate neighboring-cell state and cell-type replacement associations in spatial omics using buffered cross-fitting, spatial uncertainty, overlap checks, and contamination controls.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Spatial Omics State and Abundance Causal Analysis

## Overview

Use this skill to distinguish neighboring-cell activity at fixed composition from changes in cell-type composition in spatial transcriptomics, protein imaging, and RNA–protein co-assays. It operationalizes the SpatialCausal finding through spatial validation and diagnostic gates so that tissue structure and measurement contamination are not mistaken for biological effects. Treat observational results as adjusted associations unless the study design and identification assumptions justify causal language.

## When to Use This Skill

- Compare whether neighboring immune-cell activity or abundance relates to a receiver-cell molecular response.
- Analyze a specified cell-type replacement while preserving neighborhood composition constraints.
- Audit neighborhood findings for spatial dependence, weak support, segmentation artifacts, or signal bleed.
- Prepare an observational analysis for independent patient or spatial perturbation validation.

## Core Capabilities

1. **Verify the implementation and bound the run.** The public repository in References was accessible during authoring and contained a package directory, analyses, notebooks, and environment specifications. Before execution, inspect its current documentation, license, dependencies, and callable interfaces; record the exact commit used. Do not infer installation commands, package imports, or function signatures from the framework name. Use a documented small example or prepared-data pilot for the 15-minute target; a full cohort analysis or reproduction of the study is outside that runtime promise. If dependencies or inputs are unavailable, return a clearly marked blocked diagnostic report rather than fabricated estimates.

2. **Validate observational units.** Require unique cell identifiers, coordinates with physical units, specimen and patient identifiers, cell-type annotations, molecular measurements, and receiver outcomes. Check coordinate registration across modalities, missing measurements, segmentation quality, tissue boundaries, and annotation uncertainty. Do not treat mixed spots as individually resolved cells without an explicit measurement model. Identify which patients, specimens, and regions provide independent replication.

3. **Specify two distinct estimands.** Define sender and receiver populations, neighborhood geometry, outcome scale, state score, adjustment variables, and target population before fitting. For a state contrast, change the state of existing senders while holding composition fixed. For a replacement contrast, increase the sender fraction by a specified amount and decrease a named reference type by the same amount, holding total neighbor count fixed. Restrict shifts to feasible compositions; record how state is handled under replacement. Never interpret a product of abundance and activity as either isolated contrast.

4. **Construct auditable exposures.** Calculate cell-type proportions and within-type state scores separately, excluding the receiver from its own neighborhood. Distinguish absent senders, undefined state, and measured low activity; do not silently encode all three as zero. Record neighbor counts, score normalization, units, boundary exclusions, and retained cells. Avoid defining a sender score using the receiver outcome or fitting score transformations on held-out observations.

5. **Prevent spatial leakage.** Assign folds by biological specimen when replication permits; otherwise use spatial blocks with explicit training exclusion buffers. Inspect whether training and validation receivers share exposure neighborhoods, and size exclusions to account for neighborhood extent as well as residual dependence. Fit nuisance models and learned preprocessing on training folds only, then assemble out-of-fold estimates. Record fold maps, buffer distances, exclusions, random seeds, and failures; random cell splits alone do not establish spatial generalization.

6. **Gate estimates on support and identification.** Examine exposure distributions conditional on composition and relevant tissue covariates, residual exposure variation, and counts per fold and independent block. Flag extrapolated shifts, rare reference types, and nearly deterministic relationships between state and composition. Prespecify support rules and report exclusions and the resulting target population. Assess consistency of the defined intervention, conditional exchangeability, positivity, and whether the neighborhood exposure captures relevant interference. Neither adjustment nor cross-fitting resolves unmeasured confounding, reverse directionality, or unidentified single-slide contrasts.

7. **Quantify uncertainty at the appropriate level.** Use the verified estimator's spatial-block uncertainty procedure, with patient or specimen dependence respected where applicable. Report effect units, confidence intervals, independent block counts, and sensitivity to reasonable block choices. Account for the prespecified family of sender–receiver–outcome tests when reporting multiplicity-adjusted results. If independent replication is inadequate, label uncertainty unreliable instead of substituting cell-wise standard errors or treating thousands of cells as thousands of independent samples.

8. **Challenge contamination and validate externally.** Compare inner-neighbor and outer-ring exposures, adjust for measurable proximity artifacts, and examine segmentation and modality-specific bleed controls. The supplied study used a 15–75 micrometer outer ring; treat this as a study setting to evaluate, not a universal biological cutoff. Prespecify alternative radii and negative-control outcomes or exposures without selecting settings for significance. Reserve perturbation data, when available, from feature selection and tuning; check intervention fidelity and whether its contrast matches the observational estimand. Without perturbation data, mark causal validation unavailable.

9. **Deliver a decision-ready result.** Classify each contrast as supported association, unsupported due to overlap, artifact-sensitive, or causally interpretable under explicitly listed assumptions. Preserve inconclusive results. Distinguish robustness across diagnostics from proof of causation, and distinguish within-slide evidence from generalization across patients.

## Inputs / Outputs

**Inputs**

- A cell-level expression or protein matrix joined to coordinates, annotations, patient/specimen IDs, and quality-control metadata.
- Sender and receiver definitions; state markers or a predefined score; receiver outcomes; replacement reference type; and desired shift sizes.
- Neighborhood radii, tissue masks or boundary information, plausible confounders, fold/block settings, and analysis scope.
- Optional independent perturbation measurements, negative controls, and replicate specimens; a verified implementation environment when numerical execution is requested.

**Outputs**

- An estimand specification recording fixed quantities, changed quantities, units, adjustment rationale, assumptions, and eligible population.
- A contrast table containing sender, receiver, outcome, contrast type, replacement reference, shift, estimate, interval, multiplicity result where applicable, cell and independent-block counts, and support status.
- A diagnostic report covering fold separation, overlap, absent senders, boundary handling, block sensitivity, bleed controls, radius sensitivity, and validation availability.
- A reproducibility record containing data identifiers, exclusions, implementation commit, configuration, seed, and completed versus pending steps.

**Acceptance criteria:** Both contrast types are explicitly distinguished; each reported estimate has documented support and appropriate uncertainty; contamination checks and identification limits are visible. Within 15 minutes, deliver a bounded pilot result on prepared inputs or an explicitly incomplete diagnostic report listing concrete blockers. Do not present incomplete execution as successful numerical analysis.

## References

- [Disentangling the causal roles of cell state and abundance in spatial omics, arXiv:2612.11625v1](http://arxiv.org/abs/2612.11625v1) — source finding; Amir Asiaee, Siyuan Ma, and Hirak Sarkar, 2026.
- [SpatialCausal implementation and reproducibility materials](https://github.com/AsiaeeLab/spatialcausal) — repository linked by the paper; verify the selected revision before using its interfaces.
