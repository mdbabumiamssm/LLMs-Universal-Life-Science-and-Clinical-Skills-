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
name: 'multilingual-clinical-text-deidentification'
description: 'De-identify Spanish and Catalan clinical notes and evaluate identifier recall, residual disclosure risk, and preservation of clinical meaning before human review.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Multilingual Clinical Text De-identification and Evaluation

## Overview

Use this workflow to transform Spanish, Catalan, and mixed-language clinical notes and evaluate the results. Inspired by the CARMINA benchmark, it separates identifier detection from review of the transformed text so reviewers can find both remaining privacy risks and unintended changes to clinical meaning.

## When to Use This Skill

- Prepare clinical narratives for an authorized research, analysis, or model development project.
- Compare de-identification rules or language models on the same annotated notes.
- Investigate missed identifiers or excessive redaction across languages, note types, or identifier categories.
- Review a transformed dataset before a proposed downstream use.

## Core Capabilities

1. **Define scope and handling rules.** Record the intended use, authorized environment, identifier categories, permitted transformations, and review criteria. Keep source notes, mappings, and detailed annotations inside that environment. Use web access only for public references. If handling rules are missing, limit work to synthetic examples and flag the missing decisions.
2. **Annotate identifiers.** Assign each note a non-identifying key and a language label. Mark mixed passages separately. For each mention, record its category and zero-based Unicode character offsets with an exclusive end in the unchanged source. Cover names, contact details, record numbers, dates, and locations as specified by policy. Include relatives, staff, headers, and signatures. Have language-qualified reviewers resolve disputed boundaries and labels before scoring.
3. **Transform the text.** Apply the approved masking, generalization, or substitution rule for each category. Resolve overlapping spans before replacing from right to left. Use distinct typed placeholders for different people when relationships matter. Restrict consistent substitutions to the approved linkage scope. Keep any reversible mapping separate from the output.
4. **Measure entity detection.** Match predictions one-to-one against held-out reference mentions by note, start, end, and category. Count exact matches as TP, unmatched references as FN, and unmatched predictions as FP. Report recall as `TP / (TP + FN)` and precision as `TP / (TP + FP)` with counts by language and category. Pool counts for overall scores. Mark zero denominators as undefined. Without reference spans or aligned predictions, report the scoring limitation and perform a qualitative audit.
5. **Analyze language-specific errors.** Inspect Spanish compound surnames and particles such as “de la”, Catalan apostrophes and contractions such as “d’” and “del”, and accent variants in both languages. Examine switches between languages within notes. Separate omissions, partial masks, category errors, and unnecessary removals. Check whether a boundary error exposes any identifying text.
6. **Assess residual disclosure.** Rescan the transformed notes for surviving identifiers, including fragments and repeated mentions. Review combinations such as a small locality, a rare event, and an exact date across linked notes. Record affected note counts, the number inspected, and unresolved risks. A clean sample cannot establish anonymity for the full dataset.
7. **Verify clinical meaning.** Compare source and output for negation, diagnoses, medication doses, units, event order, and who experienced each condition. For example, changing “La mare no té diabetis” to “Té diabetis” loses the family relationship and reverses the finding. Flag material changes for correction and repeat both privacy and meaning checks after edits.
8. **Obtain human review.** Route flagged notes and a sample covering each language and note type to authorized privacy and clinical reviewers. Keep the batch on hold while material errors, unresolved risks, or required approvals remain. Record the decision, scope, and reviewed version before downstream use. Never infer approval from recall alone.

## Inputs / Outputs

**Inputs**

- Authorized source notes or synthetic examples, intended use, local identifier policy, and review criteria.
- For comparisons, a fixed evaluation set, adjudicated reference spans, and predictions from each method with its version and settings. Keep notes from the same patient together when separating development and evaluation sets.
- For an output-only audit, transformed notes and any available review records. Identify checks that require unavailable originals.

**Outputs**

- A restricted batch of transformed notes keyed by non-identifying IDs, with the transformation policy and method version recorded.
- An aggregate report with coverage, entity counts and scores where measurable, error patterns by language, residual risks, clinical discrepancies, and limitations. Exclude source excerpts and identifying values.
- A restricted review queue with note keys, issue locations, corrective actions, and retest results. Report the batch as pending review, held for correction, or approved for the documented use according to the recorded human decision.

## References

- [Clinical text anonymization with large language models: A multilingual benchmark in Spanish and Catalan using CARMINA](https://pubmed.ncbi.nlm.nih.gov/43171960/). Comput Biol Med, 2026. PMID 43171960.
