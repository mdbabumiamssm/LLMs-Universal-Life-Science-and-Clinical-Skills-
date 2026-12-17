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
name: 'single-cell-tokenization-benchmark'
description: 'Use Heimdall to compare single-cell foundation model tokenizers on fixed data splits and measure how vocabulary coverage, batch effects, and compute cost relate to clustering and cell-type annotation.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Single-Cell Foundation Model Tokenization Benchmarking

## Overview

Use Heimdall to test how encoding gene identities, expression values, and their order affects single-cell representations. Compare tokenizers on the same cells under matched model settings so that differences in clustering and cell-type annotation can be interpreted alongside gene coverage, batch sensitivity, and computational cost.

## When to Use This Skill

- Choose between tokenizer configurations for a single-cell RNA expression dataset.
- Isolate the effect of expression binning, gene ordering, or sequence truncation.
- Investigate whether a performance difference tracks missing genes, donor overlap, or technical batches.
- Reproduce an earlier comparison with the same data partitions, model settings, and seeds.

## Core Capabilities

1. **Validate the expression matrix.** Inspect the AnnData object for cells in rows, genes in columns, unique cell IDs, and aligned metadata. Identify the matrix in `X` or `layers` that matches the dataset loader. Check for nonfinite values, empty cells, and negative values in count data. Match Heimdall's `normalize`, `log_1p`, and `scale_data` settings to the recorded input transformations to avoid applying them twice.

2. **Harmonize gene identifiers.** Confirm species, identifier namespace, and annotation release for the data and each vocabulary. Map gene symbols or Ensembl IDs through a versioned reference. Keep original IDs and flag ambiguous or unmapped entries. Sum duplicate columns only when they represent additive raw counts for the same gene. Record exclusions before applying tokenizer-specific filters.

3. **Freeze the partitions.** Reuse supplied train, validation, and test assignments or create them once with a recorded seed. Group by donor when testing generalization to new donors. Check for overlapping cell IDs and groups, then point the task's predefined split configuration at the saved `obs` column. Fit shared feature selection, learned vocabularies, and data-derived bin boundaries on training cells only.

4. **Configure the comparison.** Start from one Heimdall Hydra experiment. Record the gene identity encoder (`fg`), expression encoder (`fe`), and cell constructor (`fc`). For an ordering comparison, change only the ordering rule and keep the gene set, expression encoding, and sequence limit fixed. Check token IDs, padding masks, and embedding dimensions on a small batch. Report any required change of backbone or pretrained weights as a separate model comparison.

5. **Measure coverage and truncation.** For each partition, divide the number of distinct harmonized expressed genes in the vocabulary by the total number of distinct harmonized expressed genes before vocabulary filtering. Also report the fraction of cells with no usable genes and the fraction of sequences shortened by the length limit. Count special tokens separately. Flag zero denominators as undefined and preserve the same evaluation cohort across runs.

6. **Run matched trials.** Reuse the same seed list for initialization, shuffling, stochastic tokenization, and downstream evaluation. Fix the backbone, pooling, task head, optimizer, learning-rate schedule, batch size, training budget, and stopping rule. Select checkpoints on validation data. Record tokenization, training, and inference times separately, plus peak memory, hardware, precision, and cache state.

7. **Evaluate held-out cells.** For clustering, build a neighbor graph from cell embeddings and run Leiden with fixed neighbor count, resolution, and seed. Compare clusters with reference cell types using the adjusted Rand index. For annotation, fit the same classifier on training embeddings and report test macro-F1 and per-class support. List test labels absent from training and state how they enter scoring. Without reference labels, omit label-dependent scores.

8. **Check batch sensitivity and summarize.** Compare coverage and annotation errors by batch within shared cell types. Flag batches confounded with cell type or donor, and mark sensitivity as unassessed when batch IDs are missing. Report paired differences from the baseline for each seed, their mean, and the spread across repeated runs. Identify failed runs and unmatched cells before drawing conclusions.

## Inputs / Outputs

**Inputs**

- A cell-by-gene expression dataset, preferably an `.h5ad` file, with source accession or path, release, checksum, species, and preprocessing history.
- Cell IDs, gene identifiers, mapping reference, and available cell-type, donor, batch, and split columns.
- A pinned Heimdall version or commit, baseline and candidate configurations, vocabulary or embedding resources, model settings, seeds, and compute budget.

**Outputs**

- A run manifest with dataset provenance, mapping decisions, partition assignments or their checksum, resolved configurations, software versions, and seeds.
- A table with one row per tokenizer, split, and seed covering cell counts, vocabulary coverage, truncation, downstream scores, runtime, peak memory, and completion status.
- A paired comparison with batch-specific findings, exclusions, and limitations. Recommend a tokenizer only when the measured trade-offs support the stated objective.

For a 15-minute check, use a small fixed subset spanning the available partitions and run each configuration through tokenization and a forward pass. Verify that each retained cell has one finite embedding aligned to its ID. Label this result as a smoke test and mark any unmeasured scores as pending.

## References

- [Heimdall source repository and experiment entry point](https://github.com/ma-compbio-lab/Heimdall)
- [Heimdall documentation, tokenizer tutorials, and API](https://heimdall-doc.readthedocs.io/en/latest/)
