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
name: 'pathology-cross-domain-segmentation-benchmark'
description: 'Benchmark adenocarcinoma segmentation under organ and scanner shifts using COSAS 2024 as a reference, with patient-level leakage checks, separate holdouts, and domain-specific error analysis.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Cross-Organ and Cross-Scanner Pathology Segmentation

## Overview

Evaluate how well an adenocarcinoma segmentation model transfers to unfamiliar organs or slide scanners. COSAS 2024 separates these questions by varying organs on one scanner and varying scanners for invasive breast carcinoma. Benchmark results describe performance on the evaluated images and do not establish clinical validity or readiness for diagnostic use.

## When to Use This Skill

- Design independent cross-organ and cross-scanner experiments on an authorized pathology cohort.
- Audit whether patients, slides, rescans, or preprocessing choices leaked information into model development.
- Compare frozen models on identical cases and investigate which domains account for performance differences.
- Assess whether a reported result follows the COSAS 2024 protocol or a local research design.

## Core Capabilities

1. **Verify access and evaluation scope.** Identify the dataset release, intended use, and whether the request concerns a local experiment or an official challenge result.
   - The 2024 [rules](https://cosas.grand-challenge.org/rules/) specify CC BY-NC-ND for the data, prohibit external training data, and permit pretraining only on conventional non-medical images. Check the current access route, applicable terms, and permission for the proposed use before retrieving data. Historical registration does not guarantee current access.
   - The [task descriptions](https://cosas.grand-challenge.org/tasks/) specify hidden preliminary and final tests for automated Docker submissions. Both final sets include domains seen during training as well as unseen domains. An overall final score cannot isolate unseen-domain performance.
   - The rules describe final-only ranking, while the task page also describes weighting both phases. Before issuing challenge-specific commands, verify the applicable phase, organizer instructions, container interface, evaluator version, label encoding, empty-mask handling, aggregation, and ranking method. If unresolved, document the discrepancy, omit those commands, and label any independent analysis as local.

2. **Trace each image to its source.** Record the provider, release, access date, usage terms, and file checksums. Link each image to a pseudonymous patient, specimen, slide, scan, patch coordinates, organ, scanner model, site, and pixel spacing where available. Record annotation source, mask version, class definitions, and unannotated regions. Mark unknown values explicitly.

3. **Partition by patient before tiling.** For each local experiment, keep every specimen, section, rescan, patch, and augmentation from a patient in one partition. Check patient and slide identifiers, duplicate content, and overlapping crops across partitions. Resolve overlaps before scoring. If patient linkage is unavailable, report the strongest verifiable grouping and withhold claims of patient independence.

4. **Test each shift separately.** For local studies, define the target domains before model selection and reserve independent patients from familiar domains as a comparison group.
   - **Cross-organ** — Hold out an entire organ from training and validation. Keep the scanner fixed where possible.
   - **Cross-scanner** — Hold out an entire scanner domain, specifying whether it represents a device or model. Keep organ and tumor type fixed where possible. Exclude all other scans of target patients from development.
   - Confirm that each target domain is absent from both training and validation. Report joint shifts when organ, scanner, or site changes cannot be separated. Preserve organizer partitions when evaluating the challenge protocol.

5. **Freeze preprocessing and inference.** Record resolution, tissue filtering, tile size and overlap, stain normalization and its reference, augmentation, interpolation, stitching, threshold, and postprocessing. Fit normalization parameters on training data only. Use source-domain validation to select the checkpoint and threshold. Record model and software versions, pretraining provenance, and seeds. Treat any target-domain tuning as a separate adaptation experiment.

6. **Score aligned masks.** For local analysis, verify one prediction per expected image, matching orientation, extent, resolution, and class mapping. Reconstruct overlapping tiles before counting pixels. Exclude ignored regions and report missing or invalid predictions separately.
   - For each foreground class, count true-positive (TP), false-positive (FP), and false-negative (FN) pixels on the annotated area. Compute Dice as `2TP / (2TP + FP + FN)` and intersection over union as `TP / (TP + FP + FN)`.
   - Declare the empty-mask convention before scoring. A local default is to report both-empty pairs separately and assign zero overlap when only one mask is empty. Flag images with no evaluable pixels as unscorable.
   - Average valid image scores within patient and then across patients in each domain. Show patient and image counts, excluded cases, and an equal-weight mean across domains for each experiment. When estimating uncertainty, resample patients with all their images together. Use paired cases for model comparisons.

7. **Investigate failures by domain.** Compare held-out and familiar domains under the same frozen settings. Review representative and low-scoring image–mask overlays for missed tumor, false positives in benign glands, boundary errors, blur, staining differences, and tile seams. Separate confirmed annotation or alignment issues from suspected model errors. Report sparse strata, missing metadata, and potential confounding alongside observed differences.

## Inputs / Outputs

**Inputs**

- An authorized, de-identified image manifest with patient linkage, domain metadata, partition assignments if supplied, and dataset provenance.
- For local scoring, reference masks, label and ignore codes, and saved predictions or a frozen model with its inference configuration.
- For a challenge audit, the task, phase, applicable rules, evaluator details, and any organizer-issued results.

**Outputs**

- A provenance and split audit listing the evaluation scope, domain counts by partition, overlap checks, exclusions, and unresolved limitations.
- A reproducible preprocessing and scoring specification plus separate organ and scanner tables showing comparable case counts, metrics, and failure patterns.
- If access, linkage, masks, or predictions prevent the requested evaluation, return the completed audit and identify which results remain unavailable. Never infer hidden-test scores or domain breakdowns from aggregate rankings.

## References

- [The COSAS 2024 challenge: Cross-Organ and Cross-Scanner Adenocarcinoma Segmentation for domain generalization in computational pathology](https://pubmed.ncbi.nlm.nih.gov/43014079/) — PubMed, PMID 43014079.
- [COSAS 2024 participation, data use, and submission rules](https://cosas.grand-challenge.org/rules/)
- [COSAS 2024 datasets, tasks, and evaluation phases](https://cosas.grand-challenge.org/tasks/)
