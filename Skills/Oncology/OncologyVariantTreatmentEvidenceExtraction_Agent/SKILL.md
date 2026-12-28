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
name: 'oncology-variant-treatment-evidence-extraction'
description: 'Extract variant–treatment–cancer associations from published oncology abstracts, normalize identifiers, trace evidence direction to quotations and PMIDs, and evaluate claims against expert adjudication.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Oncology Variant–Treatment Evidence Extraction

## Overview

Turn published oncology abstracts into structured claims about how a molecular alteration relates to treatment outcomes in a specific cancer. Preserve the study setting, exact supporting text and PMID so reviewers can distinguish an observed response from a claim that the alteration predicts benefit. Use the records for literature curation and research, without making individual treatment recommendations.

## When to Use This Skill

- Screen a PubMed search or a supplied abstract collection for molecular evidence of treatment response or resistance.
- Reconcile variant aliases, drug names and tumor subtypes across publications while retaining the original wording.
- Audit a literature-derived association against the passages that support it, including negative or conflicting results.
- Evaluate an extraction system using expert-adjudicated annotations from the same abstracts.

## Core Capabilities

1. **Identify the source.** For a query, record the search terms, filters and retrieval date. For each PMID, retrieve or read the corresponding title and abstract, verify that the metadata match, and preserve the exact text used for extraction. Deduplicate by PMID. Log missing abstracts, conflicting versions and unmatched citations separately. Never substitute a search snippet for the abstract.

2. **Link entities within a study group.** Identify the alteration, cancer, treatment and outcome for each cohort, experimental model or study arm. Link sentences only when they clearly refer to the same group. Exclude background mentions, enrollment criteria alone, planned analyses and prognosis without a treatment link. If multiple variants and drugs appear in lists, extract only the pairings supported by the text.

3. **Normalize each mention.** Keep the source phrase alongside the preferred label, identifier, vocabulary and mapping status. Record the vocabulary release or lookup date. Use the following defaults unless the user supplies a mapping standard.

   | Entity | Normalization rule |
   | --- | --- |
   | Gene and alteration | Resolve human gene aliases to HGNC symbols and IDs. Use reference-qualified HGVS for a sequence variant when the accession, version and change can be verified. Preserve protein-only shorthand without inferring a DNA change, transcript or genome build. |
   | Other alterations | Retain fusion partners and their reported order, copy-number direction, exon ranges and compound genotypes. Keep class-level findings at the stated level of specificity. |
   | Treatment | Map each named ingredient to an NCI Thesaurus (NCIt) code. Preserve the complete regimen and distinguish combinations, sequential therapies and comparators. Keep a drug class at class level when no agent is named. |
   | Cancer | Map to the most specific OncoTree code supported by the text. Preserve histology and primary site. Keep metastatic site, stage and molecular subgroup as separate qualifiers. |

   Use `exact`, `broader`, `ambiguous` or `unmapped` for each mapping. Set unresolved IDs to `null` and record the reason. A broader code cannot establish equivalence between two subtypes.

4. **Classify the reported result.** Record the endpoint, comparator, time point, study design and clinical or preclinical setting when available. Use `observed` for outcomes in a defined group and `predictive` only when the abstract explicitly links the alteration to differential treatment effect. Assign direction from the reported outcome.

   | Direction | Decision rule |
   | --- | --- |
   | `benefit` | The group responded, showed sensitivity or had a favorable outcome relative to the stated comparator. |
   | `resistance` | The abstract explicitly reports resistance or reduced sensitivity. Preserve whether it was intrinsic or acquired if stated. |
   | `no_response` | The authors explicitly observed no response. Do not infer a resistance mechanism. |
   | `no_association` | The analysis found no association or no significant difference for the specified endpoint. Preserve the statistical wording and avoid claiming equivalence. |
   | `unclear` | The abstract links the entities but leaves the direction uncertain. Route the claim to review. |

   For example, if a variant-defined cohort responded to a two-drug regimen, record one observed benefit for the regimen. Neither component receives a separate benefit claim. A statement that the variant did not predict response can coexist with that observation as a distinct finding.

5. **Verify quotations and provenance.** Capture the shortest verbatim passage that supports the result, including negation and qualifiers. Add a separate context span when the cohort or regimen appears earlier. Store the source field and zero-based, end-exclusive Unicode character offsets for each span. Check that slicing the unchanged field reproduces the quote exactly and that the spans together support all three entities and the direction. Hold unsupported links for review. Merge repeated mentions of the same claim within a PMID while retaining all supporting spans. Keep conflicting endpoints, arms, time points and publications separate.

6. **Evaluate against expert adjudication.** Use a held-out set of complete abstracts, including abstracts with no eligible claims. For a new reference set, have two domain experts independently mark all eligible claims and spans without seeing predictions. Record disagreements, the adjudicator's resolution and its rationale. Freeze the resolved labels and matching rules before scoring.

   Match predictions one-to-one within each PMID on alteration or genotype, complete regimen, cancer, group, endpoint, comparator, time point, claim type and direction. Use agreed identifiers or explicitly adjudicated aliases. Two missing IDs alone never establish a match. Count matched claims as true positives, unmatched predictions as false positives and missed reference claims as false negatives. Report micro-precision, recall and F1 with raw counts and mark undefined ratios as `null`. Audit quotation support separately. If only extracted candidates were reviewed, report the reviewed count and accepted fraction. Recall and F1 require exhaustive reference annotations.

## Inputs / Outputs

**Inputs**

- Supply PMIDs, PubMed URLs, a bounded PubMed query or records containing titles and abstracts with source identifiers.
- Optionally specify cancer types, alteration classes, treatment filters, eligible study designs, vocabulary releases and an expert-adjudicated reference set.

**Outputs**

Return structured JSON or equivalent tables. Use empty collections for zero results and `null` for absent values. Account for every input, including records that could not be processed.

| Collection | Required contents |
| --- | --- |
| `sources` | Input ID, PMID, PubMed URL, title, publication date, retrieval or source version, screening status and reason. |
| `claims` | Claim ID, PMID, variant or genotype, regimen and cancer with raw and normalized fields, study setting, group, endpoint, comparator, time point, claim type, direction, supporting spans and review status. |
| `review_queue` | Source or claim ID, unresolved mention or disputed link, relevant text, candidate mappings if available and reason for review. |
| `evaluation` | Review status, reference version, evaluated PMID count, matching rules, counts, metrics, quotation audit and error categories. Use `pending` with empty metrics when expert labels are unavailable. |

Before returning, verify that every claim resolves to one source PMID and that every quotation passes the span check. Keep records without a verified PMID in the review queue. Report processed and remaining counts if the batch is incomplete.

## References

- [Variantscape: retrospective study of large language model-based extraction of variant-treatment-cancer associations from published oncology abstracts](https://pubmed.ncbi.nlm.nih.gov/43243292/)
- [HGVS Recommendations for the Description of Sequence Variants: 2016 Update](https://pubmed.ncbi.nlm.nih.gov/26931183/)
- [OncoTree: A Cancer Classification System for Precision Oncology](https://pubmed.ncbi.nlm.nih.gov/33625877/)
- [Standard operating procedure for curation and clinical interpretation of variants in cancer](https://pubmed.ncbi.nlm.nih.gov/31779674/)
