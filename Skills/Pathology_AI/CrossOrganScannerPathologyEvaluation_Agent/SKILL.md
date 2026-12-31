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
name: 'cross-organ-scanner-pathology-evaluation'
description: 'Evaluate adenocarcinoma segmentation across unseen organs and scanners using patient-level splits, per-domain metrics, uncertainty estimates, and stain and magnification sensitivity tests.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Cross-Organ and Cross-Scanner Pathology Segmentation Evaluation

## Overview

Use the two COSAS 2024 tasks to design separate tests of how well an adenocarcinoma segmentation model generalizes to unseen organs and scanners. Compare performance on independent patients from familiar and held-out domains so that a high pooled score cannot hide a weak domain. Treat the workflow below as a local, challenge-informed evaluation unless compatibility is verified.

## When to Use This Skill

- Test whether a frozen model generalizes to an organ or scanner absent from development.
- Audit a pathology evaluation for patient leakage, acquisition differences, or confounded comparisons.
- Compare models on the same cases, investigate the weakest domain, or assess sensitivity to stain and image scale.
- Check whether a proposed evaluation supports comparison with COSAS 2024 results.

## Core Capabilities

1. **Check permissions and benchmark scope.** Record the release, task, access date, and applicable data agreement. The [published rules](https://cosas.grand-challenge.org/rules/) specify CC BY-NC-ND for challenge data, prohibit external training data, and restrict pretraining to conventional non-medical images. Confirm the intended use against the actual release terms before processing or sharing data. Before claiming compatibility, verify model provenance, official partitions, label mapping, evaluator version, aggregation, ranking, and submission requirements against organizer materials. Document discrepancies or inaccessible requirements and keep local scores separate from official results.

2. **Audit acquisition and labels.** Link each patch to its slide, specimen, and pseudonymous patient. Record organ, histology, site, stain protocol or batch, scanner make and model, objective magnification, native and effective micrometres per pixel on both axes, pyramid level, crop coordinates, and resampling history. Mark missing values explicitly. Check image and mask orientation, spatial alignment, class definitions, and ignored regions. Never infer pixel spacing from nominal magnification alone.

3. **Enforce patient separation.** Assign each patient to one partition per evaluation fold before tiling. Keep serial sections, rescans, overlapping crops, and augmentations together. Audit patient intersections and duplicate image content across training, validation, and test partitions. Block scoring if overlap remains or patient linkage cannot establish separation. For fixed official splits, report unresolved issues without silently reassigning cases.

4. **Isolate the shift.** Tabulate patient counts by organ, scanner, site, and split. Reserve independent source-domain test patients as the reference for each comparison. Exclude the target domain from training and validation.
   - For the organ test, hold out an organ and compare it with source organs scanned on the same scanner model.
   - For the scanner test, hold out a scanner model while keeping organ and histology fixed. Keep paired rescans together in the test partition.
   - Match or stratify by site, stain, and physical resolution where possible. If organ and scanner change together without a matched reference, report a joint shift and withhold single-factor attribution.

5. **Freeze the evaluation.** Select preprocessing, stain references, checkpoint, threshold, and postprocessing using source development data only. Record versions and seeds. Apply the same pipeline to both test cohorts. Verify one prediction per expected region, map predictions to the reference grid, and count overlapping pixels only once. Report missing or invalid predictions and their effect on coverage.

6. **Score each domain.** For local evaluation, sum true-positive, false-positive, and false-negative pixels over valid tissue per patient, domain, and class. Compute Dice as `2TP / (2TP + FP + FN)` and intersection over union as `TP / (TP + FP + FN)`. If both masks are empty, report the case separately and omit the undefined overlap from the mean. Score a one-sided empty mask as zero. Report false-positive area on reference-negative cases and show all denominators.

7. **Quantify the gap and uncertainty.** Average patient scores within each domain, then give domains equal weight within each cohort. Report each held-out score, its difference from the matched source mean (held-out minus source), and the lowest held-out domain mean with its name and patient count. Compute 95% percentile bootstrap intervals by resampling patients, keeping all observations from each patient together and preserving pairs across models or rescans. Recompute gaps and the minimum in each replicate. Record the seed and replicate count. Flag sparse groups and mark unsupported estimates unavailable.

8. **Test stain and magnification sensitivity.** Repeat inference on the same regions, changing one factor at a time. Compare native stain with a prespecified normalization fitted on source data. Separately compare native resolution with prespecified pixel spacings at a fixed physical field of view. Use nearest-neighbor interpolation for categorical masks. Report paired changes by domain with uncertainty, distinguish simulated resampling from real rescans, and skip physical-scale tests when spacing is unknown.

9. **Review failures systematically.** Sample low-scoring cases, false positives, missed lesions, and randomly selected controls from each domain. Inspect aligned image, reference, and prediction overlays. Log the case key, domain, error type, extent, suspected cause, supporting evidence, and review status. Separate tissue artifacts, boundary errors, stain variation, and possible annotation discrepancies. Refer ambiguous labels for pathology review and reserve any resulting model changes for a new evaluation.

## Inputs / Outputs

**Inputs**

- Authorized, de-identified images or patch references, annotation masks, valid-region masks, class definitions, acquisition manifest, patient linkage, and split assignments.
- Frozen model and inference settings or aligned predictions with provenance. Sensitivity tests require rerunnable inference or predictions for each paired condition.
- Dataset terms and, for compatibility checks, the applicable challenge protocol and evaluator.

**Outputs**

- A reproducible split and acquisition audit with patient counts, exclusions, leakage checks, confounders, and the evidence supporting the compatibility assessment.
- A results table keyed by model, shift, domain, cohort, class, and condition with coverage, patient counts, scores, intervals, source gaps, worst-group results, and paired sensitivity changes.
- A de-identified failure log and concise interpretation. Identify blocked analyses and missing inputs explicitly so incomplete runs cannot be mistaken for completed evaluations.

## References

- [The COSAS 2024 challenge: Cross-Organ and Cross-Scanner Adenocarcinoma Segmentation for domain generalization in computational pathology](https://pubmed.ncbi.nlm.nih.gov/43014079/).
- [COSAS 2024 tasks, datasets, and evaluation phases](https://cosas.grand-challenge.org/tasks/).
- [COSAS 2024 participation, data use, and submission rules](https://cosas.grand-challenge.org/rules/).
