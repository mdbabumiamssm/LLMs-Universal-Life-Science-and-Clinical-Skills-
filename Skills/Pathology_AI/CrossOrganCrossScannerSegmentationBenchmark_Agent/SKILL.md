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
name: 'cross-organ-cross-scanner-segmentation-benchmark'
description: 'Benchmark adenocarcinoma segmentation on unseen organs or scanners using patient-disjoint splits, matched physical fields of view, and per-domain scores with uncertainty, guided by COSAS 2024.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Cross-Organ and Cross-Scanner Pathology Segmentation Benchmarking

## Overview

Evaluate how well an adenocarcinoma segmentation model generalizes to a new organ or slide scanner. Following the two COSAS 2024 tasks, isolate each source of variation where the data allow and compare unseen domains with held-out patients from familiar domains. Report each domain separately so that a large cohort cannot hide failures in a smaller one.

## When to Use This Skill

- Design or audit a benchmark that holds out entire organs or scanner models.
- Check whether repeat scans, related patches, or differences in physical scale could explain a performance gap.
- Compare frozen models on the same patients and identify where each misses tumor or oversegments benign tissue.
- Determine whether a result can be compared directly with a published COSAS result.

## Core Capabilities

1. **Establish the evaluation protocol.** Default to a local benchmark. For a COSAS comparison, identify the exact task, phase, and published result, distinguishing competition entries from organizer reference models.
   - Record dated evidence for authorized data access, release, license, official partitions, and access to test labels or the organizer scoring service. A training download alone cannot establish test performance.
   - Check permitted training data, pretraining, automation, and submission rules. Verify the official evaluator version, foreground encoding, ignored pixels, empty masks, scoring unit, aggregation, and ranking procedure.
   - The COSAS Tasks page describes weighting both test phases, while Rules describes final-test-only ranking. Resolve this against the applicable organizer protocol before reporting a rank. If access, rules, or scoring cannot be verified or matched, label the result **local, not directly comparable** and list the gaps. Preserve official partitions and scores separately from local analyses.

2. **Define domains before inspecting results.** For cross-organ evaluation, hold the scanner model fixed and vary organ. For cross-scanner evaluation, hold organ and histology fixed and vary scanner model. Tabulate patients by organ, scanner, and site. Where factors cannot be separated, report the joint shift and avoid attributing the gap to one factor.

3. **Build a patient-disjoint manifest.** For each local fold, reserve every patient represented in the target domain for testing. Keep all their specimens, serial sections, rescans, slides, and derived tiles out of development. Score only eligible target images in that domain.
   - Sort the remaining patient IDs and use a recorded seed and allocation fractions to assign patients to training, validation, and a seen-domain test group. Propagate assignments to images before tiling or augmentation.
   - Require zero patient, specimen, slide, and duplicate-image overlap across splits within each fold. Confirm that the held-out domain is absent from training and validation. Resolve conflicts before scoring. If all patients were rescanned on every scanner, reserve a patient subset for testing and exclude all target scans of development patients.
   - If patient linkage is unavailable, mark disjointness unverified. Never substitute patch IDs for patients or claim patient-level uncertainty from unlinked patches.

4. **Match physical scale and field of view.** Verify micrometers per pixel (MPP) on both axes at the extraction level. Choose a common target MPP and tile size. For each axis, compute `field_um = tile_px × target_mpp` and read `round(field_um / native_mpp)` source pixels before resampling. Record the actual field, stride, border handling, and transforms.
   - Use antialiased image downsampling and nearest-neighbor mask resampling. Check orientation and image–mask alignment with overlays. If calibration is missing, flag the affected cases and report pixel-only results separately. Objective magnification alone cannot establish MPP.

5. **Freeze inference and score each domain.** Fit stain normalization on training data and select the checkpoint, threshold, and postprocessing using source validation only. Check the provenance of supplied predictions against the fold. Blend overlapping probabilities before thresholding on the reference grid. Count each annotated pixel once and exclude padding and ignored regions.
   - For local binary evaluation, sum true-positive (TP), false-positive (FP), and false-negative (FN) pixels per patient within each domain. Compute `Dice = 2TP / (2TP + FP + FN)` and `IoU = TP / (TP + FP + FN)`. A single empty mask scores zero against a nonempty mask. Record both-empty pairs separately and exclude them from the local overlap mean. Flag cases without evaluable pixels.
   - Average defined patient scores equally within each domain. Report eligible and scored patient counts, slides, exclusions, and missing predictions. Mark incomplete coverage explicitly. If both groups exist, report the mean across seen domains minus the mean across unseen domains, weighting each domain equally within its group.

6. **Quantify uncertainty and characterize failures.** Within each domain, bootstrap patients with replacement, keeping all their observations together. Record the seed and replicate count. Report the 2.5th and 97.5th percentiles as a 95% interval. Use identical patient draws for paired model differences and preserve shared patient IDs across domains when estimating gaps. With fewer than two evaluable patients, report the interval as unavailable.
   - Review representative false positives, missed tumor, and boundary errors alongside typical cases. Record the selection rule, affected patients, denominator, and de-identified case IDs by domain. Check tissue folds, blur, staining, and annotation ambiguity on overlays. Separate observed errors from suspected causes and keep test cases out of tuning.

## Inputs / Outputs

**Inputs**

- Authorized, de-identified images or patch coordinates, reference masks or official scoring access, label definitions, and a patient-to-slide linkage table.
- Organ, histology, stain, site, scanner manufacturer and model, scan ID, native MPP on each axis, pyramid level, and image dimensions. Mark unknown values explicitly.
- Frozen model or saved predictions with training provenance, target domains, split settings, preprocessing configuration, and any applicable organizer protocol.

**Outputs**

- A versioned manifest with one row per image per fold, linking patient, specimen, slide, scan, image, and mask IDs to acquisition metadata, coordinates, task, domain, split, and exclusion reason.
- A run record with data and manifest checksums, model and code versions, environment, seeds, transforms, scoring conventions, leakage checks, and evidence for the comparability decision.
- A per-patient score table, a per-domain summary with intervals and coverage, and a failure review. Reconcile every expected test image with a prediction or documented exception. Where only aggregate organizer scores are available, identify which analyses remain unavailable.

## References

- [The COSAS 2024 challenge: Cross-Organ and Cross-Scanner Adenocarcinoma Segmentation for domain generalization in computational pathology](https://pubmed.ncbi.nlm.nih.gov/43014079/) — PMID 43014079.
- [COSAS 2024 tasks, datasets, and test phases](https://cosas.grand-challenge.org/tasks/)
- [COSAS 2024 data use and submission rules](https://cosas.grand-challenge.org/rules/)
