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
name: 'evidence-based-guideline-drafting'
description: 'Draft or update clinical practice guidelines by linking PICO questions, screened studies, outcome certainty and minimally important differences to recommendations for expert review.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Evidence-Based Clinical Guideline Drafting

## Overview

Use this workflow to turn a clinical question and a documented evidence search into a guideline draft for expert review. Trace each proposed recommendation to study results, explain whether the effects are likely to matter to patients, and identify uncertainties that could change the decision.

## When to Use This Skill

- A guideline panel needs a focused clinical question, eligibility criteria and a reproducible search plan.
- A review team needs evidence tables and an interpretation of benefits and harms across studies.
- A panel needs to assess whether an observed effect meets a minimally important difference (MID) or how many patients achieved a defined response.
- New evidence, conflicting findings or a revised threshold may change an existing recommendation.
- Reviewers need to audit a draft for unsupported claims, missing citations or unresolved judgments.

## Core Capabilities

1. **Define the question.** Assign a question ID and specify the population, intervention, comparator and outcomes (PICO). Record the setting, target users, relevant subgroups and follow-up periods. Prioritize patient-important benefits and harms. Prespecify eligible study designs and exclusion criteria, and log later changes with reasons.

2. **Document retrieval and screening.** Build searches from PICO terms and synonyms. Record each source, exact query, filters, date, coverage and result count. Distinguish searches performed from searches proposed. Deduplicate records and group multiple reports of one trial under one study ID. Log title, abstract and full-text decisions, exclusion reasons, inaccessible reports and disagreements awaiting adjudication.

3. **Extract verifiable evidence.** Create one row per study, comparison, outcome and time point. Cite the report identifier and page, table or figure for each estimate. Record design, population, arm sizes, events or summary statistics, effect measure, units, confidence interval, scale direction, missing data, funding and disclosed interests. Label derived values and retain their inputs and calculation. Mark unavailable values explicitly.

4. **Build GRADE-style outcome profiles.** Group estimates only when populations, comparisons, outcome definitions and follow-up are compatible. Report relative and absolute effects where supported, with the source of baseline risk. Explain any pooling method or summarize incompatible results separately. For each outcome, justify provisional certainty using risk of bias, inconsistency, indirectness, imprecision and publication bias. Flag unassessed domains and explain conflicting results.

5. **Assess clinical importance.** Give each candidate threshold an ID. Record its source, derivation method, population, instrument, units, direction, time point and intended use. Check applicability before comparing an effect with a threshold.
   - For a compatible between-group MID, describe where the estimate and confidence interval fall relative to both the null effect and the MID. An interval can exclude the null while spanning effects below and above the MID. In that case, report uncertainty about clinical importance.
   - For a within-person responder threshold, compare proportions meeting the definition in each arm when available. Never infer individual response rates from group means.
   - If credible thresholds disagree, report how the interpretation changes across them. If none applies, mark clinical importance as uncertain and explain the gap. Statistical significance alone cannot establish patient benefit.

6. **Construct an Evidence-to-Decision record.** Assign a decision ID and link the question, outcome profiles and applicable threshold IDs. Weigh benefits and harms alongside certainty, patient values, resource use, equity, acceptability and feasibility. Separate sourced findings from panel judgments and unknowns. Record divergent views, conflicts of interest and any documented recusals or mitigation.

7. **Draft the recommendation.** Specify who is affected, the action, comparator, setting and exceptions. State the proposed direction and strength separately from evidence certainty. Apply the panel’s documented decision rules and cite the rule used. If the evidence or rules leave the decision unresolved, defer it and identify what the panel must decide. Link the rationale directly to the decision, supporting and conflicting studies, and every threshold that influenced the wording.

8. **Audit and obtain expert review.** Reconcile screening counts and check for duplicate participants, inconsistent units, reversed effect directions and omitted harms. Trace every recommendation back to source locations. For each threshold, verify its links to the decision and recommendation or record why it was unused. Flag any discrepancy that could change the conclusion and withhold the affected recommendation until resolved.
   - Keep a dated version history with reviewer, role, affected IDs, concern, proposed change, resolution, dissent and approval status. Preserve prior decisions and reopen review when evidence or wording changes.
   - Mark the output **Draft — expert review required**. Finalization requires documented approval of the exact version by qualified clinical and guideline methods experts. Never infer approval from automated checks or silence.

## Inputs / Outputs

### Inputs

- Clinical question or existing guideline, target population, setting and intended audience.
- Available protocol, eligibility criteria, outcome priorities, search limits and evidence cutoff date.
- Available study reports, search exports, evidence tables, threshold sources and patient preference data.
- Panel decision rules, conflict disclosures, prior versions and review records when available.

### Outputs

Return one versioned draft with the following linked records. Use stable IDs across updates so reviewers can follow a change from its source to the affected wording.

| Record | Minimum contents |
| --- | --- |
| Scope and screening log | Question ID, PICO, eligibility rules, queries, dates, counts, report IDs and dispositions |
| Evidence table and outcome profiles | Study IDs, source locations, estimates, uncertainty, applicability and certainty rationale |
| Threshold register | Threshold ID, source, type, value, fit, interpretation and linked decisions and recommendations or reason for nonuse |
| Decision and recommendation records | Decision ID, recommendation ID, proposed wording or reason for deferral, evidence links, trade-offs and unresolved questions |
| Review log | Version, date, changes, conflicts, reviewer judgments, outstanding issues and approval status |

If the available time or sources limit coverage, label the draft **Partial**, list the work completed and identify the remaining searches, screening or verification steps. Distinguish missing evidence from evidence of little or no effect.

## References

- [CPGLM: An Agentic Workflow for Drafting Clinical Practice Guidelines with Minimally Important Difference Context](http://arxiv.org/abs/2612.25099v1)
- [GRADE Evidence to Decision frameworks for clinical practice guidelines](https://pubmed.ncbi.nlm.nih.gov/28917831/)
- [Minimal important change and difference in health outcome: An overview of approaches, concepts, and methods](https://pubmed.ncbi.nlm.nih.gov/37714259/)
