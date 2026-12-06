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
name: 'biomedical-kg-retrieval-reranking'
description: 'Design and audit TRKG-inspired biomedical knowledge graph completion using LLM candidate retrieval, reinforcement reranking, leakage-resistant evaluation, and provenance for hypothesized edges.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Biomedical Knowledge Graph Retrieval and Reranking

## Overview

This skill guides research on biomedical knowledge graph completion through LLM candidate retrieval followed by reinforcement-trained reranking, grounded in the TRKG finding. It separates verified method details from proposed adaptations and evaluates retrieval coverage, ranking quality, leakage, and evidence provenance. Predicted edges remain hypotheses requiring independent validation, never established biomedical facts or clinical recommendations.

## When to Use This Skill

- Reproduce or assess TRKG for missing head or tail prediction in biomedical graphs.
- Design candidate retrieval and reranking experiments for drug, disease, gene, protein, or phenotype relations.
- Audit graph splits, negative sampling, candidate coverage, or ranking metrics.
- Produce traceable candidate edges for expert review and subsequent experimental validation.

## Core Capabilities

1. **Verify methods and available artifacts.** Start with the References, inspect the accessible paper, supplement, and linked repository, and record access date, version, and verification limits. The publisher abstract describes a shared query/entity LLM encoder trained contrastively with hard negatives, inner-product candidate search, and multiple-choice reranking trained with TRKG-GRPO and KL regularization. These are verified at abstract level; inspect the full methods and code before claiming exact reproduction.

   At authoring on 2026-12-06, the publisher search result confirmed the title, date, and method summary; direct PubMed and publisher-page fetches failed. The public repository was accessible and its README described bundled datasets and training entry points. The abstract claims code, data, and checkpoints are available, but downloadable trained checkpoints were not independently verified. Recheck artifact paths, licenses, dependencies, model revisions, and dataset versions before execution; base-model download instructions alone do not establish trained-checkpoint availability.

2. **Define a bounded experiment.** Specify query direction, relation types, entity universe, graph snapshot, evaluation regime, hardware, and time budget. For a 15-minute workflow, deliver a source/artifact audit, split audit, and a small inference evaluation if compatible checkpoints are available. Full contrastive or reinforcement training is a separate, explicitly scoped run; missing resources produce an honest blocked-run report and executable experiment specification, not fabricated metrics or a claim of completed reproduction.

3. **Build leakage-resistant splits.** Normalize entity identifiers and aliases before splitting; group duplicate triples and inverse or equivalent relations so they cannot cross partitions. Declare transductive, entity-disjoint inductive, or temporal evaluation and enforce its constraints. Construct graph neighborhoods, hard-negative mining, and training prompts from the training partition only; inspect descriptions and external evidence for held-out links or future information. A transductive entity catalog may include held-out entities, but held-out edges must not enter training context. Record unresolved pretrained-model contamination separately.

4. **Retrieve candidates reproducibly.** Encode each query and eligible entity using the verified Stage 1 configuration, retrieve a fixed top-K by inner product, and persist IDs, scores, and retrieval order. The reported method searches the full entity set; label relation-type restrictions or alternative retrievers as adaptations. Fit preprocessing and negative selection without test labels, exclude known training positives from negatives, and acknowledge that unobserved edges can be true. Fix K on validation data; never insert the gold entity into validation or test candidates to improve apparent coverage.

5. **Train or apply the reranker.** Present retrieved candidates with stable entity IDs and an explicit option-to-ID mapping. For reproduction, inspect the implementation of reward computation, group normalization, KL reference policy, sampling, and optimization rather than substituting a generic GRPO recipe. Use training labels for rewards, validation data for checkpoint selection, and a frozen test set for final evaluation. Record reward components, group size, KL coefficient, model/checkpoint revisions, prompt template, candidate ordering, seeds, and compute budget. Check position bias with candidate-order permutations and define deterministic handling of malformed or out-of-set answers.

6. **Measure both stages fairly.** Report candidate Recall@K before reranking and filtered MRR and Hits@k for the same evaluation queries before and after reranking. State query count, relation breakdown, head/tail aggregation, tie handling, and filtering convention; remove other known correct answers only inside the evaluation scorer, never from model inputs using held-out labels. Preserve the target answer during filtering.

   A multiple-choice selection alone does not define a full ranking. Document the implementation's ranking rule, or label an adaptation such as moving the chosen entity first while preserving remaining retrieval order. If scoring only the candidate list, label metrics as candidate-limited; assign zero reciprocal rank and zero hits to retrieval misses and report conditional-on-retrieval metrics separately. Claim full-universe ranking metrics only when a complete ordering or explicitly defined fallback ordering exists. Compare retrieval-only, untrained reranking, and trained reranking with identical candidate sets, and report latency and invalid-output rate alongside quality.

7. **Preserve evidence and uncertainty.** Emit each proposed edge with source and target identifiers, relation, graph version, retrieval score, reranking result, model revision, run ID, supporting evidence references, and an explicit `hypothesis` status. Distinguish evidence supporting the exact relation from general contextual material; generated rationales are not independent evidence. Store unavailable support as missing and retain contradictory evidence. Keep predictions separate from curated assertions and route promotion to independent expert or experimental validation; ranking scores are not calibrated probabilities of biomedical truth.

## Inputs / Outputs

**Inputs**

- Graph triples, stable entity identifiers and descriptions, relation schema, snapshot dates, and evidence provenance.
- Training/validation/test partitions or a declared splitting policy, including inverse-relation and duplicate mappings.
- Query set, candidate-universe definition, K, metric conventions, seeds, runtime budget, and available compute.
- Accessible paper/artifact links, repository revision, model and checkpoint identifiers, and applicable data/model licenses.

**Outputs**

- Verification manifest distinguishing observed artifacts, publisher claims, inaccessible resources, and proposed adaptations.
- Split/leakage audit with overlap checks, temporal restrictions, and unresolved contamination risks.
- Reproducible configuration or bounded run record, including resource limits and completion status.
- Candidate and hypothesis-edge records with IDs, scores, provenance, and uncertainty status.
- Evaluation report containing denominators, retrieval coverage, ranking protocol, baseline comparisons, and failure counts; use `not run` when execution was unavailable.

**Completion check:** Within the bounded workflow, confirm that required identifiers resolve, split checks are recorded, every reported metric comes from an executed evaluation with a stated denominator, and every proposed edge carries hypothesis status and provenance fields. A blocked-run report is a valid audit deliverable but does not count as successful model execution. Do not silently expand the run or present planned training as completed work.

## References

- [TRKG: Two-Stage LLM Retrieval and Reinforcement Reranking for Biomedical Knowledge Graph Completion — PubMed source finding, PMID 43133589](https://pubmed.ncbi.nlm.nih.gov/43133589/). Supplied finding: Bioinformatics, 2026 Dec 3; direct record access was unsuccessful during authoring.
- [TRKG — publisher record and abstract, DOI 10.1093/bioinformatics/btag908](https://academic.oup.com/bioinformatics/advance-article/doi/10.1093/bioinformatics/btag908/9186186). Method summary and artifact-availability claims were checked through the indexed publisher abstract; full methods remain to be inspected for reproduction.
- [TRKG implementation repository](https://github.com/2391134843/TRKG). Accessible repository and README describe the two stages, data layout, training scripts, and evaluation entry points; pin a revision and verify individual artifacts before use.
