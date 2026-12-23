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
name: 'heimdall-single-cell-tokenization-benchmark'
description: 'Use Heimdall to compare single-cell RNA tokenizers on held-out studies, audit gene coverage and truncation, and isolate tokenizer effects with matched models and expression baselines.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Single-Cell Foundation Model Tokenization Benchmarking with Heimdall

## Overview

Use Heimdall to test how gene identity, expression encoding and sequence order affect a downstream task on the same cells. Compare each change against a fixed reference tokenizer and track how much expression survives each step. Report effects within each study and model configuration so readers can judge whether they transfer.

## When to Use This Skill

- Compare tokenizers or replace one Heimdall component while keeping the backbone fixed.
- Investigate whether identifier mismatches, gene panels or sequence limits explain a performance gap.
- Audit a single-cell benchmark for study overlap, preprocessing leakage or sensitivity to baseline choices.

## Core Capabilities

1. **Define the comparison.** Specify the downstream task, reference tokenizer, component to vary, primary metric, held-out unit, seeds and compute budget before scoring. For cell-type annotation, a useful primary metric is macro recall across a prespecified set of supported classes. Define how to handle labels absent from training and report their prevalence separately.

2. **Validate the expression matrix.** Confirm that rows represent cells and columns represent genes. Check unique study-qualified cell IDs, metadata alignment, species, assay, label definitions and missing values. Identify the exact AnnData matrix or layer and its transformation history. Check raw counts for finite, nonnegative, integer-like values. Flag empty cells and distinguish unmeasured genes from measured zeros. Resolve conflicting matrix descriptions before preprocessing.

3. **Trace provenance and freeze splits.** Apply the study-level checks motivated by PMID 43218833.
   - Link each cohort to its original study accession, publication, release, donor and sample where available. Reconcile repeated atlas imports and keep shared donors, duplicate cells and related samples together.
   - For each pretrained checkpoint, compare study identifiers and aliases with its dated training inventory. Record the evidence as matched, no documented match or unknown. Study records alone cannot establish whether a particular cell was used.
   - Hold out whole studies for testing and use separate training studies for validation where feasible. Otherwise group validation by donor within training. Verify disjoint groups and tabulate cells, donors and label support by split. If only donor holdout is possible, limit claims to donor transfer. Without reliable group IDs, restrict results to exploratory analysis.
   - Save one cell-to-split assignment for all methods. Verify that Heimdall's loaded split indices reproduce it before fitting.

4. **Map genes and measure coverage.** Preserve original identifiers and map them to each vocabulary using a versioned, species-specific annotation. Document Ensembl suffix handling, symbol aliases and ambiguous mappings. Sum duplicate raw-count columns only when they represent additive observations of the same gene. Record unresolved, merged, excluded and out-of-vocabulary features separately.
   - Report vocabulary coverage as distinct eligible canonical genes in the vocabulary divided by all distinct eligible canonical genes. Report mapping losses against the original feature count.
   - For each cell, divide raw counts represented after mapping, vocabulary filtering and truncation by the same original library total at each stage. Count each source feature once. Mark unavailable counts or zero denominators as undefined. Summarize distributions by study and cell type.

5. **Control preprocessing.** Record quality filters, normalization target, log transform, feature selection, scaling, zero handling and binning in execution order. Fit cohort-dependent statistics, vocabularies, variable genes and bin edges on training cells only. Apply frozen choices to validation and test cells. Inspect `Heimdall/cell_representations.py` for transforms applied before splitting. Supply fold-specific inputs and disable redundant transforms if needed.

6. **Construct and inspect sequences.** Pin the Heimdall revision and inspect the resolved Hydra configuration. Trace `Fg` for gene identity, `Fe` for expression encoding and `Fc` for ordering, length adjustment and reduction. Record tie-breaking, sampling seed, `max_input_length`, special tokens, padding and masks.
   - Trace a short cell, a tied expression profile and an overlength cell from features to model inputs. Check gene–value alignment, valid token indices, masked padding and repeatability under the same seed.
   - Report lengths before and after truncation, fraction of cells truncated, genes discarded and empty sequences. To isolate order, select the same genes first and permute only their positions. If ordering changes which genes survive, report a joint selection and ordering effect.

7. **Run matched experiments.** Use the pinned checkout's `train.py` and a task configuration that loads the frozen splits. Inspect the resolved configuration for unintended differences. Disable stale preprocessing caches with `cache_preprocessed_dataset_dir=null` when changing inputs or folds.
   - Pair runs by fold and seed. Match backbone, head, initialization policy, training cells, preprocessing, optimizer, update budget and checkpoint selection. Record parameter counts and token counts. Separate comparisons that also change architecture, pretraining or cohort composition.
   - For annotation, fit a regularized logistic regression baseline on normalized expression and repeat it with each cell masked to the genes its tokenizer retained. Keep normalization factors, classifier, tuning budget and scored cells fixed across these baselines. Include a training-majority predictor for context.
   - Select settings on validation data alone. If the trainer logs test scores each epoch, withhold them from selection and report only the validation-selected checkpoint.

8. **Evaluate robustness and attribution.** Compute candidate minus reference scores on identical held-out cells for each study and seed. Report per-class support, paired differences and an equal-study mean. Average seeds within studies before estimating uncertainty across independent studies. With too few studies for reliable intervals, show individual differences.
   - Repeat paired comparisons while varying one factor at a time, such as sequence cap, shared vocabulary, normalization, reference cohort, classifier or metric. Separate donor and study holdouts. Flag rank reversals and missing pairs.
   - Compare full and masked expression baselines to assess information loss. Attribute a difference to one tokenizer component only when the remaining settings match. State which alternatives remain plausible.

## Inputs / Outputs

**Inputs**

- A cells-by-genes matrix, gene identifiers, expression layer history, study and donor metadata, task labels and dataset accessions.
- A Heimdall revision, reference and candidate configurations, mapping release, vocabularies, model settings, seeds and resource limits. Include checkpoint identifiers and training inventories when available.

**Outputs**

- **Run manifest** with input and vocabulary checksums, mapping decisions, study provenance, split assignments, software versions, commands, resolved configurations and seeds.
- **Audit table** with cell and gene counts, exclusions, label support, vocabulary coverage, retained counts and truncation by study, split and tokenizer.
- **Benchmark report** with one row per task, study, fold, seed and configuration. Include the scored cell count, metric, baseline, paired difference and run status. Summarize sensitivity results, uncertainty and confounders separately from controlled comparisons.

For a 15-minute check, use a fixed small subset that preserves group boundaries and run the reference and one variant through evaluation. Label this a pilot. If execution is incomplete, return the validated inputs, diagnostics and pending runs. Leave unmeasured scores blank.

## References

- [Heimdall repository and experiment entry points](https://github.com/ma-compbio-lab/Heimdall)
- [Heimdall: Disentangling tokenizer design in single-cell foundation models](https://pubmed.ncbi.nlm.nih.gov/43172223/)
- [Study Provenance and Evaluation Sensitivity in Single-Cell Foundation Model Benchmarks (PMID 43218833)](https://pubmed.ncbi.nlm.nih.gov/43218833/)
