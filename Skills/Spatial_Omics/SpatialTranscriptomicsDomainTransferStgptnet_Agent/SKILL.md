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
name: 'spatial-transcriptomics-domain-transfer-stgptnet'
description: 'Fine-tune stGPTNet on annotated spatial transcriptomics sections, transfer tissue domains to independent samples, and compare domain agreement and spatial coherence with unsupervised clustering.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Spatial Transcriptomics Domain Transfer with stGPTNet

## Overview

stGPTNet combines pretrained scGPT gene expression representations with a spatial graph to learn tissue domains from annotated sections. This workflow tests whether those domain labels transfer to independent sections by measuring both agreement with withheld annotations and spatial coherence. A smooth map alone can conceal missed boundaries or a prediction that assigns every spot to one domain.

## When to Use This Skill

- Transfer an established tissue domain vocabulary from labeled reference sections to new spots or cells.
- Assess whether a fine-tuned stGPTNet model generalizes to another specimen, donor, or assay platform.
- Compare supervised transfer with unsupervised domain discovery and audit whether target annotations influenced either result.

## Core Capabilities

1. **Define independent splits.** Assign whole samples to training, validation, and test sets before fitting any transformations. Keep serial sections and technical replicates together, grouping by donor for claims about new donors. If only within-donor sections are available, report that limitation. Reserve test annotations separately and record who or what accessed them at each stage.

2. **Match expression to the checkpoint.** Check the selected stGPTNet example for the expected matrix orientation, expression scale, gene identifiers, and scGPT vocabulary. Preserve raw counts, resolve duplicate gene mappings, and report matched and discarded genes per section. Apply the documented normalization and tokenization once. Fit any learned feature selection or scaling on training data only. Stop if no compatible genes remain.

3. **Align coordinates and build spatial graphs.** Join expression rows to coordinates by the unique pair `(section_id, observation_id)` and restore expression row order. Resolve duplicate keys, missing matches, and nonfinite coordinates before graph construction. Check axis order, origin, and units against a tissue image or array layout. Build each section’s graph separately using the documented neighbor rule. Inspect isolated nodes and edges spanning tissue gaps.

4. **Adapt the model.** Pin the stGPTNet revision and follow the matching example under `stGPTNet/`. Load the compatible scGPT weights, configuration, and vocabulary. Encode domains from the training annotations and restrict supervised loss to labeled training observations. Record trainable and frozen layers, graph settings, optimizer, learning rate, seed, and stopping rule. Select the checkpoint using validation samples only.

5. **Transfer domains.** Freeze the selected model, preprocessing settings, and class order. Predict each held-out section using its expression and local graph without loading its annotations. Preserve observation IDs and save predictions before scoring. Report any fitting on unlabeled target data as a separate adaptation experiment.

6. **Run unsupervised comparisons.** Use the same retained observations for an expression-only baseline such as Leiden clustering on a PCA neighbor graph and a spatial method from `Unsupervised_domain_detection_methods/`. Choose resolution or cluster count without test annotations. Record which methods fit each target section independently. Keep cluster IDs separate from transferred domain names.

7. **Score domain agreement.** After locking all predictions, join independent annotations by observation key. Compute adjusted Rand index and normalized mutual information on the same annotated subset for every method. For named predictions, also report macro F1 and a confusion matrix using the predefined domain mapping. Count reference domains absent from training and disclose scoring exclusions. Never use test labels to rename clusters. Mark agreement as unavailable for unlabeled sections.

8. **Measure coherence and audit leakage.** On a common coordinate-based graph per section, divide the number of undirected edges joining identical predictions by the total number of edges, excluding self-loops. Report an undefined score for an empty graph. Compare with within-section label permutations that preserve domain sizes. Inspect domain frequencies and boundary maps for collapse or excessive smoothing. Summarize results per section and average across independent samples with equal weight. Flag any test annotation use in filtering, tuning, checkpoint selection, or postprocessing and exclude affected runs from independent performance claims.

## Inputs / Outputs

### Inputs

- Spot-by-gene or cell-by-gene expression matrices with gene identifiers, expression scale, section and observation IDs, sample provenance, and platform metadata.
- Coordinates keyed to observations, their units and orientation, and an optional tissue image or array layout for alignment checks.
- Reference domain annotations, a split manifest, and optional independent target annotations reserved for scoring.
- A versioned stGPTNet implementation, compatible scGPT model files, and the selected baseline configurations.

### Outputs

- A table with one row per retained target observation, its section and observation IDs, coordinates, predicted domain, optional model scores, and baseline cluster IDs.
- Spatial maps and a per-section comparison of annotation coverage, domain agreement, spatial coherence, and domain frequencies, with an independent-sample summary.
- A run record linking the selected checkpoint, class mapping, gene coverage, coordinate checks, excluded observations, split assignments, model and baseline settings, and annotation access history.

Verify that output keys match the retained target keys exactly and that no independent sample spans splits. If training or scoring is incomplete, identify the last completed step and leave uncomputed metrics unavailable.

## References

- Do VH, Vuong TL, Vo NS, Canzar S. [stGPTNet: fine-tuning foundation models enables transferable domains in spatial transcriptomics](https://pubmed.ncbi.nlm.nih.gov/43245065/). *Bioinformatics*. 2026 Dec 28.
- [stGPTNet implementation, experiments, and baseline methods](https://github.com/CamiLQDTULab/stGPTNet)
- [scGPT foundation model and pretrained checkpoint documentation](https://github.com/bowang-lab/scGPT)
