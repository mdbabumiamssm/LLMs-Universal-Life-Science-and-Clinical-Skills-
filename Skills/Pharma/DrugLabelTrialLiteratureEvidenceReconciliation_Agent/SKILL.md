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
name: 'drug-label-trial-literature-evidence-reconciliation'
description: 'Reconcile US and UK drug label claims with ClinicalTrials.gov records and PubMed or Europe PMC publications, documenting product matches, source versions, and discrepancies for expert review.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Drug Label, Trial, and Literature Evidence Reconciliation

## Overview

Trace a drug label claim to the relevant trial registration and published analyses. Preserve each source’s wording, jurisdiction, and date so reviewers can distinguish conflicting findings from differences in product, population, or follow-up.

## When to Use This Skill

- Compare US prescribing information with a UK Summary of Product Characteristics (SmPC) for a specific indication.
- Identify which registered study and publication support a clinical studies statement in a label.
- Investigate differences in endpoints, participant counts, efficacy estimates, or adverse event frequencies across sources.
- Reconstruct the evidence available when a particular label version was issued.

## Core Capabilities

1. **Define the comparison.** Record the claim, indication, target jurisdictions, and evidence cutoff. If no cutoff is specified, use the retrieval date. Log each database, exact query, filters, search date, and reasons for excluding plausible matches.
2. **Match products.** Search by brand, generic name, and development code. Compare active ingredients, salt or strength basis, dosage form, release characteristics, route, and strength. Record the manufacturer or authorization holder and product identifiers when available. Keep unresolved formulations separate even when they share a brand.
3. **Anchor label versions.** Retrieve each jurisdiction’s professional label. Capture its URL, document identifier, revision date, access date, and relevant section or table. For a historical review, flag unavailable versions and keep later documents outside the cutoff analysis.
4. **Identify the registered trial.** Search ClinicalTrials.gov by NCT number or sponsor protocol code, then by intervention and indication if needed. Check arms, enrollment, eligibility, and outcome timing against the label. Record the registry version date and distinguish planned outcomes from posted results. Consult record history before describing a change in endpoints.
5. **Link publications.** Search PubMed and Europe PMC by NCT number, protocol code, and trial acronym. Follow registry references and confirm that each paper reports the study. Record the matching passage and PMID, PMCID, or DOI. Deduplicate database entries for the same paper while retaining distinct primary, subgroup, follow-up, and pooled analyses. Mark links based only on study characteristics as provisional.
6. **Compare like measures.** Align treatment arms, analysis population, endpoint definition, time point, and data cutoff. Preserve original units, numerators, denominators, effect measures, and uncertainty intervals where reported. Show any conversions separately. For example, check whether a smaller denominator reflects a safety population before flagging a count discrepancy.
7. **Classify and verify.** Mark each comparison as aligned, explained difference, unresolved discrepancy, not comparable, or insufficient evidence. Cite the evidence for any explanation and label hypotheses explicitly. Verify every reported value against its source locator and record the question an expert must resolve for each open issue.

## Inputs / Outputs

**Inputs**

- Start with a product name, label excerpt, trial identifier, or publication identifier and the claim or question to investigate.
- Use supplied documents, jurisdictions, indication, formulation, date limits, and study filters when available. If a starting identifier maps to several products, report the candidates and the missing detail needed to select one.

**Outputs**

Return a scope statement and a source-linked evidence table. Use one row per claim, trial, population, and time point. Split rows when a pooled analysis or a different formulation would obscure the comparison.

| Claim and product | US label | UK SmPC | ClinicalTrials.gov | Publication | Assessment | Expert review question |
|---|---|---|---|---|---|---|
| Indication, arms, endpoint, population, time point | Linked version, section, finding | Linked version, section, finding | Linked NCT record, version, outcome, result | Linked article, table or passage, finding | Link basis, status, rationale | Unresolved issue and evidence needed |

Append the search log and a list of coverage gaps. Distinguish “not reported in reviewed source,” “no matching record found,” and “source inaccessible.” Identify abstract-only evidence. If the time limit interrupts the search, mark the output partial and list the outstanding searches. Never interpret missing evidence as a zero event count or infer regulatory approval from a trial or paper alone.

## References

- [Pubcrawl on GitHub](https://github.com/nickjlamb/pubcrawl) — source project connecting US and UK drug labeling, ClinicalTrials.gov, PubMed, and Europe PMC.
