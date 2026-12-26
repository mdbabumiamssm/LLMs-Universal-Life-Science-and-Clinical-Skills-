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
name: 'heimdall-single-cell-tokenization-benchmarking'
description: 'Use Heimdall to compare single-cell tokenizers under matched preprocessing and leakage-aware splits, quantify vocabulary coverage and information loss, and report reproducible downstream results.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Single-Cell Foundation Model Tokenization Benchmarking with Heimdall

## Overview

Use Heimdall to test how encoding gene identities and expression values affects a single-cell foundation model on a specified downstream task. Track what each tokenizer retains from the same cells so that differences in vocabulary coverage, sequence length, or data selection can inform the interpretation of performance.

## When to Use This Skill

- Compare gene ordering, expression encoding, vocabulary, or sequence length while holding other choices fixed.
- Investigate whether a tokenizer disproportionately drops genes or expression from particular donors, batches, or cell types.
- Reproduce a Heimdall experiment or audit whether its splits and preprocessing support the reported comparison.

## Core Capabilities

1. **Document the input representation.** Record the dataset accession, release, checksum, organism, assay, annotation source, and cell and gene counts before and after filtering. Identify the matrix layer, axis order, expression scale, gene identifier namespace, mapping version, and duplicate handling. Preserve stable cell IDs through every transformation.

2. **Define the evaluation split.** Specify the target population, prediction task, primary metric, and independent unit before fitting anything. For generalization to unseen donors, assign whole donors to train, validation, and test sets. For transfer across studies, hold out entire studies and check for shared donors. Verify that cell IDs, duplicates, and protected groups do not cross partitions. Flag missing group metadata and unknown overlap with pretraining data.

3. **Freeze shared preprocessing.** Reuse one split manifest and the same filtering, normalization, and feature selection rules across strategies. Fit data-dependent steps, including learned vocabularies and global bin edges, on training cells only. Apply frozen parameters to validation and test cells. Record the source and version of any fixed external vocabulary.

4. **Specify the Heimdall comparison.** Pin the repository revision and choose a baseline from its experiment configurations. Record gene selection, ordering and tie handling, expression encoding, zero handling, special tokens, padding, and truncation. Compare resolved Hydra configurations before running. Change one component per ablation and match the backbone, initialization policy, training budget, tuning budget, seeds, and evaluation code. Identify comparisons that also change the model or checkpoint as whole-system comparisons.

5. **Check the tokenized inputs.** Run each configuration on the same small set of training cells. Verify cell and label alignment, token ranges, masks, sequence lengths, and behavior for empty sequences. If cached preprocessing cannot be traced to the current data, split, and settings, use `cache_preprocessed_dataset_dir=null` for the check where supported by the pinned revision.

6. **Measure coverage and information loss.** Start from the shared matrix before tokenizer-specific filtering. For each cell, count distinct expressed genes and the subset with a gene-specific vocabulary match. Divide the second count by the first for coverage. Track mapping failures, vocabulary misses, selection losses, and truncation separately, assigning each lost gene to its first exclusion stage. Exclude padding, special tokens, and generic unknown tokens from retained gene counts.

   When aligned raw counts are available, divide counts for retained genes by total counts over the same starting genes to measure retained expression mass. Mark zero denominators as undefined and report their frequency. For binned values, report how many distinct input values collapse into each occupied bin. For rank-only encodings, state that absolute expression magnitudes are lost. Summarize per-cell distributions by split and relevant subgroup.

7. **Evaluate paired runs.** Select settings on validation data and score frozen configurations on the same held-out cells. Report exclusions and failed predictions for each strategy. If the evaluated cell sets differ, show a paired comparison on their intersection and disclose its size. Report scores by seed and split, differences from baseline, and uncertainty across independent units when supported. For donor-level generalization, resample donors together with all their cells.

## Inputs / Outputs

**Inputs**

- A versioned cell-by-gene matrix with expression units, gene identifiers, stable cell IDs, labels, and available donor, batch, and study metadata.
- A Heimdall revision, baseline and candidate settings, vocabulary resources, downstream task, metric, split policy, seeds, and compute budget.
- For an audit, existing split assignments, resolved configurations, logs, and predictions where available.

**Outputs**

- A reproducibility manifest with dataset provenance, preprocessing order, split assignments and overlap checks, software versions, resolved configurations, run commands, and seeds.
- A coverage and loss table keyed by tokenizer, split, and subgroup, including denominators, empty sequences, and reasons for gene loss.
- A downstream results table keyed by dataset, task, tokenizer, split, and seed, with sample sizes, metric definition, score, paired difference, uncertainty method, and run status.

For a 15-minute check, prioritize split validation, configuration comparison, and the shared training-cell sample. If full evaluation is incomplete, label the report preliminary, distinguish measured values from pending results, and include the remaining run commands. Withhold comparative conclusions when leakage or unmatched evaluation conditions remain unresolved.

## References

- [Heimdall on GitHub](https://github.com/ma-compbio-lab/Heimdall) — Python framework, experiment configurations, and usage examples for single-cell tokenization research.
