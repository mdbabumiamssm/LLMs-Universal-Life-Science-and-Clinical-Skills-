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
name: 'protein-variant-effects-evolutionary-tuning'
description: 'Prepare and evaluate protein substitution and indel datasets using permuted evolutionary tuning of ProtT5, with verified implementation access and leakage-aware DMS comparisons.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Protein Variant Effects with Evolutionary Tuning

## Overview

This skill organizes research evaluation of permuted evolutionary tuning (PET), which adapts ProtT5 through homolog-to-homolog sequence translation. The source study reports improved zero-shot substitution and insertion/deletion prediction; this workflow emphasizes reproducibility, assay context, and leakage-aware evaluation rather than assuming those gains transfer to new proteins. Predictions remain research outputs, not clinical classifications or experimentally established fitness measurements.

## When to Use This Skill

- Preparing protein substitutions, insertions, or deletions for sequence-based variant-effect prediction.
- Comparing untuned ProtT5 against family-specific PET using deep mutational scanning (DMS) measurements.
- Assessing whether homolog retrieval or dataset overlap explains apparent prediction gains.
- Planning a documented reproduction or a small feasibility pilot before allocating full tuning resources.

## Core Capabilities

1. **Verify implementation and model access.** Read the versioned paper and linked repository before constructing commands. As checked on 2026-12-03, the public repository lists `pet.py`, `compute_fitness.py`, `label_checkpoint.py`, `utils.py`, and `evotuning.yml`; their presence does not establish that an end-to-end run has been validated. The base model card exposes `Rostlab/prot_t5_xl_uniref50`; a downloadable PET-tuned checkpoint was not verified. Record repository commit, dependencies, licenses, model revision, tokenizer, weight access, and available GPU memory. Inspect actual entry points and configuration before giving executable instructions. Confirm that the model includes its decoder and language-model head; encoder embeddings alone cannot perform the required sequence scoring. Report unresolved access or implementation questions explicitly.

2. **Normalize and validate variant datasets.** Require a reference accession/version, wild-type sequence, and unambiguous coordinate convention. Preserve original mutation notation and reconstruct the full mutant sequence for every row. Check reference residues, coordinate bounds, inserted residues, deletion intervals, and resulting sequence lengths. Distinguish substitutions, insertions, deletions, and mixed edits; equal sequence length alone does not prove substitution-only status. Preserve assay identity, biological endpoint, experimental score direction, replicate information, and missing-value flags. Deduplicate within an assay while retaining provenance; do not collapse distinct assay conditions. Quarantine malformed records and unsupported alphabets or variant classes instead of silently repairing them.

3. **Prepare homologs and control leakage.** Retain retrieval query, database version/date, search settings, raw sequence identifiers, and sequence hashes. Remove duplicate homologs and audit exact matches to evaluated mutant sequences. Define protein/family clusters before selecting development and final evaluation sets; document identity and coverage thresholds. Keep homolog clusters across evaluation groups separate when assessing cross-family generalization. Within-protein experiments should also group duplicate mutants and related mutation positions where appropriate. Distinguish permitted unlabeled family adaptation from forbidden use of held-out DMS labels. Report pretraining overlap as unknown when the original corpus cannot be audited. Compare results before and after removing evaluation-sequence overlaps, without claiming that exact-match filtering eliminates all homology leakage.

4. **Apply the documented tuning method conditionally.** The paper uses unmasked, permuted homolog pairs, with shifted decoder targets and fresh permutations each epoch. It applies LoRA to attention q/k/v/o projections, rank 4 and scaling factor 1, using AdamW at learning rate 3e-4. Its reported downstream checkpoint is step 400, selected without DMS labels. Substitutions use wild-type-relative masked marginals; indels use teacher-forced mean log-likelihood conditioned on wild type. Consult the full Methods for preprocessing, batching, context windows, and optimizer settings before execution. These are paper settings, not verified command-line arguments. Confirm how the implementation handles self-pairs, special tokens, padding, score normalization, and long sequences. Never shuffle residues as a substitute for permuting homolog assignments. Resolve paper/code discrepancies and record deviations before presenting a reproduction. Treat mixed edits, stop-gains, frameshifts, and variants outside the context limit as unverified until the implementation establishes support.

5. **Compare substitutions and indels fairly.** Score the same accepted variants with untuned and tuned models, retaining per-model failure flags. Hold preprocessing, sequence windows, score direction, and evaluation membership fixed. For substitution-only multi-mutants, state whether independent position scores are summed and avoid interpreting that sum as an epistasis estimate. Do not apply masked substitution marginals to indels. Compare insertion and deletion strata separately where counts permit, and inspect length-change dependence. Additional baselines require their own verified scoring support; no model should receive an indel score merely because it accepts sequence input.

6. **Evaluate against DMS and assess generalization.** Compute Spearman correlation within each assay after aligning the documented experimental score direction. Report sample counts, exclusions, missing predictions, and undefined correlations for constant or insufficient data. Compare models on paired coverage and also disclose full coverage so exclusions cannot hide failures. Use a pinned ProteinGym release and its aggregation definitions when reproducing benchmark summaries; do not pool unrelated DMS scales. Report paired changes with uncertainty resampled at the protein or family level, rather than treating correlated variants as independent. Stratify by assay endpoint, mutation count, indel length, and homology depth when supported by adequate sample sizes. Keep held-out labels out of checkpoint selection, hyperparameter tuning, and score calibration. Separate local results from published reference values and explain differences in datasets and protocols.

7. **Return a bounded, auditable result.** Within 15 minutes, complete input checks and an implementation/readiness report, or a small scoring pilot if dependencies, weights, and compute are already available. Full homolog retrieval, model downloads, tuning, and benchmark reproduction are outside this time guarantee. Use status `ready`, `pilot_complete`, or `blocked`, with explicit completed and pending steps. A blocked report is a valid preflight artifact, not a successful prediction run. Never fabricate scores to satisfy the time target. Schedule larger runs only within the requested scope and resource budget.

## Inputs / Outputs

**Inputs**

- Wild-type FASTA and variant table containing `variant_id`, `protein_id`, `assay_id`, mutation notation, coordinate convention, and preferably `mutant_sequence`.
- DMS measurements and assay metadata for evaluation; measurements may be absent for inference-only research.
- Retrieved homolog sequences or access to a documented retrieval service, plus data provenance and split definitions.
- Verified base model and optional family-specific adapter/checkpoint, implementation revision, software environment, and compute/time budget.

**Outputs**

- Validation report with accepted/rejected counts, reasons, supported variant classes, and unresolved ambiguities.
- Run manifest recording data hashes, retrieval settings, sequence transformations, split assignments, model/adapter revisions, seeds, configuration, and runtime.
- Prediction table, when execution succeeds: identifiers, variant class, model revision, score method, raw score, score direction, window/length information, and failure status.
- Evaluation table, when labels exist: assay and protein identifiers, variant class, paired sample size, baseline/tuned Spearman values, paired difference, and uncertainty method.
- Research report distinguishing observed results, leakage limitations, reproducibility deviations, and pending experiments. With absent labels, provide predictions and quality checks only; do not infer accuracy.

Accept a pilot as complete only when every input row is accounted for, accepted predictions are finite, model and data provenance are recorded, and failed or unsupported records remain visible. Return these artifacts in the user-requested format and location; do not create ancillary files without task need.

## References

- [Source finding: Permuted Evolutionary Tuning Improves Protein Language Modeling for Variant Effect Prediction, arXiv:2612.04304v1](http://arxiv.org/abs/2612.04304v1).
- [Versioned full text and Methods](https://arxiv.org/html/2612.04304v1) — tuning and scoring protocol; distinguish this protocol from the additional evaluation safeguards prescribed here.
- [PET implementation](https://github.com/saarshoer/PET) — verify the current code, environment, and checkpoint availability before running.
- [ProtT5-XL-UniRef50 model card](https://huggingface.co/Rostlab/prot_t5_xl_uniref50) — base model access; this is not a PET-tuned checkpoint.
