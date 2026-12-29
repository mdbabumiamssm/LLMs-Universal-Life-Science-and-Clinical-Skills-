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
name: 'histology-to-single-cell-expression-prediction'
description: 'Use VOICE to infer single-cell gene expression from H&E images, verify spatial alignment, and evaluate predictions against measured RNA in patient-separated and tissue-separated cohorts.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Histology-to-Single-Cell Gene Expression Prediction

## Overview

Use VOICE (Morph2Mol) to estimate gene expression for individual cells in hematoxylin and eosin (H&E) images. The checkpoint defines the predicted gene set, while the spatial assay determines which predictions can be evaluated. Keep inferred values separate from experimental measurements throughout the analysis, including in maps and downstream exports.

## When to Use This Skill

- Check whether a VOICE release, its image encoder and an H&E slide are ready for inference.
- Prepare cell-centered crops or align segmented cells with a spatial RNA assay such as Xenium.
- Generate direct predictions or compare them with predictions that use reference-cell retrieval.
- Assess generalization to new patients or tissue types using independent measurements.

## Core Capabilities

1. **Verify the release.** Follow the repository’s model link and record the resolved model ID, code commit, checkpoint revision and applicable access terms. Check that both stage checkpoints, `config.json`, ordered `genes.tsv` and separately licensed UNI2-h weights are accessible and compatible. If required assets are missing, report the exact blocker and continue input checks without claiming inference.

   - **Consider Morph2Mol as an alternative to direct VOICE prediction.** The Hugging Face link for `zchx/VOICE-23M` resolves to `zchx/Morph2Mol-23M`. The model card lists 6,029 output genes. Verify coverage against the pinned `genes.tsv`. When the checkpoints match, compare direct prediction with Morph2Mol retrieval and fusion using an eligible tissue bank and matching weights. Report these as modes of one model.

2. **Define independent comparisons before fitting.** Map each slide, section and crop to a patient, specimen and tissue type. Keep related sections and duplicate images together. Fit preprocessing, gene selection and fusion weights using training data only.

   - **Patient-separated comparison.** Hold out entire patients within represented tissues. Exclude their cells from training, tuning and retrieval banks.
   - **Tissue-separated comparison.** Hold out the entire tissue type and its patients. Exclude that tissue from training, tuning, retrieval and fusion fitting. Use direct prediction when same-tissue references would violate the split.
   - Audit the pretrained model and reference sources against each holdout. Pooled banks lack per-cell source identifiers. If overlap cannot be ruled out, label independence unverified. Report results by tissue as descriptive when the checkpoint has already seen that tissue.

3. **Register the image and assay.** Record slide dimensions, pyramid level, downsampling, micrometers per pixel on each axis, coordinate origin, axis order and orientation. Save the transform from assay coordinates to source-image pixels. Preserve original coordinates and link each transformed centroid and polygon to a unique slide and cell ID.

   Overlay boundaries and landmarks at the center and edges of the tissue. Check for swapped axes, reflections, scale errors and local drift. Record landmark residuals in micrometers, out-of-bounds cells and ambiguous matches. Resolve systematic errors before scoring. For adjacent sections or multicell spots, compare only at a defensible shared regional resolution and label the result accordingly.

4. **Prepare and test a small region.** Use measured image resolution with `predict/segment.py` or supply polygons in the source image frame. For prepared slides, verify that `expr_row` links each crop to the correct boundary and corresponding assay row when available. Check the release geometry against the configuration. The documented workflow resizes a 55 µm field of view to 224 × 224 pixels. Keep crop-local vertices distinct from slide coordinates.

   Run `predict/predict.py` with `--image`, `--cells` and `--mpp` or with `--prepared`, plus `--release` and a new `--out` path. Keep target RNA out of inference. Before scaling up, verify one output row per retained cell, gene order, finite values and agreement between exported centroids and the image overlay.

5. **Identify the prediction scale.** In direct mode, AnnData `X` contains inferred `log1p` expression. A reference bank alone adds standardized retrieval scores in `layers["R"]`. With a matching bank and fusion weights, `X` contains fused gene scores and `layers["A"]` retains direct predictions. Record the mode, bank, weights and genes using the direct fallback. Never store any of these values as measured counts.

6. **Evaluate against matched RNA.** Join by verified slide and cell IDs or a documented one-to-one spatial match. Resolve gene identifiers and score only shared, assayed RNA targets. Preserve measured zeros and mark unassayed genes as missing. Report matched and excluded cells and genes with reasons.

   Compare methods or modes on the same specimens and patient-separated splits. Score each against measured spatial transcriptomics using identical registered cells or regions and the genes common to both predictions and the assay. For spatial agreement, aggregate each gene over the same prespecified tissue bins. Report Spearman correlation of predicted and measured bin means and Jaccard overlap of their highest-expression bins using a prespecified percentile and tie rule. Summarize paired differences by patient.

   Calculate per-gene Spearman correlations across matched cells within each held-out slide. Flag constant or insufficiently observed genes as undefined. Use absolute error only when predictions and measurements share a documented scale. Summarize slides within patients, then patients within tissues, giving each patient equal weight. Report both split designs separately with patient counts and, when feasible, patient-level bootstrap intervals. Without matched RNA, report inference and image quality checks only.

## Inputs / Outputs

**Inputs**

- For whole slides, use calibrated H&E images (SVS, NDPI or MRXS via OpenSlide) with `cells.npz` polygons in source pixels, supplied or generated by segmentation.
- For prepared slides, supply cell crops, `manifest.csv.gz` (`expr_row`, `patch_path`) and `patch_cell_boundaries.npz` with crop-local polygons. Verify that source-pixel centroids loaded as `(y_pixel, x_pixel)` align with the image after export to AnnData `obsm["spatial"]` in `(x, y)` order.
- Patient, specimen, slide, tissue and cell identifiers, plus registration information for paired assays.
- Compatible model release and encoder. Retrieval additionally requires an eligible reference bank, with matching gene weights for fusion.
- For evaluation, an independent measured expression matrix, gene panel, assay coordinates and measurement units or transformation history.

**Outputs**

- A readiness and alignment report with model provenance, image calibration, coordinate transform, overlay checks, exclusions and unresolved blockers.
- After inference, a separate cell-by-gene prediction object with cell IDs, spatial coordinates, ordered genes, prediction mode and scale. Preserve the original assay unchanged. Label all inferred expression **Predicted** in matrices, layers, plots and exports. Label assay values **Measured** and identify the spatial unit.
- For eligible comparisons, a split manifest and per-gene results with coverage, patient and tissue summaries, and any limits on independence. State which comparisons could not be evaluated and why.

## References

- [VOICE — direct and retrieval-based prediction of in-situ single-cell gene expression, arXiv:2608.08366](https://arxiv.org/abs/2608.08366)
- [Morph2Mol-23M model card — checkpoints, training provenance and output scales](https://huggingface.co/zchx/Morph2Mol-23M)
- [Morph2Mol_HE_ST_Pred — Morph2Mol and VOICE code, input formats and inference instructions](https://github.com/Luosanj/Morph2Mol_HE_ST_Pred)
