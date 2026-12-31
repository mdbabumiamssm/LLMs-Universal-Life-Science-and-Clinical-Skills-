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
name: 'rectal-mri-structured-report-audit'
description: 'Structure rectal cancer MRI narratives with field-level evidence and audit extraction against paired synthetic records for missingness, unit errors, unsupported assertions and staging conflicts.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Auditable Rectal Cancer MRI Report Structuring

## Overview

Convert a radiologist’s written rectal cancer MRI staging narrative into a versioned structured record and trace each extracted finding to the source text. Use paired synthetic narratives and labels to test whether extraction preserves documented findings, uncertainty and omissions. The workflow covers text after interpretation and provides no image interpretation or clinical validation.

## When to Use This Skill

- Map staging narratives to a new or revised reporting template.
- Compare extractors or prompt versions on the same held-out synthetic cases.
- Test how omissions, negation, conditional fields and mixed measurement units affect extraction.
- Investigate discrepancies between a narrative, a structured prediction and a reference label.

## Core Capabilities

1. **Define the reporting schema.** Record the schema ID, version and source template. For each field, specify its key, type, allowed values, canonical unit, required status, applicability rule and null codes. Map dataset columns to keys explicitly. If definitions are missing, flag unmapped fields and exclude them from scoring with reasons. Never reconstruct a published template from its field count.

2. **Build a stratified test set.** Sample paired cases or generate valid structured records first, then render synthetic narratives. Stratify by documented stage, applicability, omission pattern and unit. Record the random seed, case IDs and counts per stratum. Keep variants of one record in the same split. Audit each generated pair for lost, changed or added claims, retain revision history and quarantine unresolved pairs. Hide targets from the extractor until predictions are frozen.

3. **Anchor each finding to evidence.** Work from the unchanged narrative. Store the raw phrase, normalized value and one or more zero-based, end-exclusive character spans. Include negation, uncertainty, anatomical landmarks and temporal qualifiers. Verify that each span reproduces its quote. Preserve competing statements separately and distinguish current findings from prior comparisons.

4. **Resolve missingness in dependency order.** Evaluate the parent field before its dependents. Retain the following distinctions in the audit even when the export format collapses several states to null.

   | Narrative or rule | Audit state | Evidence to retain |
   | --- | --- | --- |
   | A value or negative finding is stated | `documented` | Quote and span, including any negation |
   | The text explicitly says a finding cannot be assessed | `explicit_null` | Quote, span and stated reason |
   | An applicable field is silent | `implicit_null` | Empty spans and a missing-field flag if required |
   | A known parent value disables a field | `not_applicable` | Rule ID and parent evidence |
   | The parent is unknown or the evidence conflicts | `unresolved` | Available spans and the unresolved dependency or conflict |

   Never convert silence to a negative finding or a numeric zero. If a disabled field has a documented value, preserve the evidence and flag a rule conflict.

5. **Normalize measurements.** Retain the original number, unit, comparator, range and measurement site. For a millimetre target, multiply centimetres by 10. For example, “2.4 cm from the anal verge” yields 24 mm for that distance only. Preserve range endpoints and inequalities. Flag ambiguous units or landmarks instead of guessing.

6. **Check consistency and route discrepancies.** Validate types, allowed values, required fields and parent rules. Compare stated stages across findings and impression, then apply only consistency rules from the selected schema version. Record both sides of each conflict without assigning a new stage. Require radiologist review of every unresolved or consequential discrepancy before accepting the affected record. Keep the original extraction, review decision and rationale.

7. **Score and explain errors.** Join frozen predictions to references by unique case ID. Report unmatched IDs, exclusions and denominators. Compare categorical values using the declared vocabulary and numeric values after unit conversion using a prespecified tolerance, defaulting to exact agreement. Report null-state agreement separately. For free text, record the comparison method and inspect omitted or added claims.

   - **Field errors** include omitted, extra or incorrect values, wrong null states and unit errors. Break down counts and agreement by field, stratum and mandatory subset.
   - **Unsupported assertions** are predicted claims without supporting narrative evidence, even if a synthetic label agrees.
   - **Staging conflicts** include incompatible stage statements in the narrative and predictions that contradict the documented stage. Distinguish the two origins.

   Allow overlapping flags and count distinct affected cases separately. Flag suspect reference labels for adjudication without silently changing them. With no paired labels, report evidence and consistency findings only.

## Inputs / Outputs

**Inputs**

- Case IDs, unchanged synthetic or authorized de-identified narratives, and a versioned schema or reporting template.
- For benchmarking, paired target records, dataset release, split membership and extractor configuration. For generation, supply sampling rules, desired stratum counts and a seed.
- Keep clinical text within the authorized environment. Use public references only for schema or dataset documentation.

**Outputs**

- A structured draft per case with schema version, field values, audit states, source spans and normalization steps.
- A discrepancy log keyed by case and field with error category, evidence, reference value when available, rule ID, review status and adjudication.
- For benchmarks, a run manifest and field-level results with separate summaries of unsupported assertions and staging conflicts. Label synthetic results as agreement with generated targets. Accuracy on real clinical narratives requires separate validation.

## References

- [An Audited LLM Framework and Synthetic Text Dataset for Structuring Rectal Cancer MRI Narratives](http://arxiv.org/abs/2612.46971v1) (arXiv, version 1).
