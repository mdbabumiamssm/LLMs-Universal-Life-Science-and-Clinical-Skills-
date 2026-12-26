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
name: 'faers-agentic-signal-investigation'
description: 'Investigate FAERS drug–event reporting signals with reproducible disproportionality screening, six context checks and agent-assisted evidence review for expert pharmacovigilance triage.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# FAERS Pharmacovigilance Signal Investigation

## Overview

Use the FDA Adverse Event Reporting System (FAERS) to identify drug–event pairs reported disproportionately often and investigate competing explanations. Combine reproducible counts with separate assessments of the core association and its clinical context so experts can decide which signals warrant follow-up. Spontaneous reports lack a reliable exposed-population denominator and cannot establish incidence, comparative safety or causation.

## When to Use This Skill

- Screen a defined FAERS release window for candidate drug–event associations.
- Audit a signal that changed after a quarterly update, terminology revision or comparator change.
- Investigate whether published studies, trial results or FDA labeling support a signal in myeloma, leukemia or lymphoma.
- Prepare a prioritized, traceable review queue for pharmacovigilance and hematology specialists.

## Core Capabilities

1. **Freeze the analysis plan and releases.** Specify the cutoff, eligible indications, drug roles, event definitions, comparator, minimum counts, screening rules and sensitivity analyses before inspecting results. Record each noncumulative quarter, source URL, retrieval date, checksum, schema, row counts and missing quarters. For large extracts, query partitioned Parquet with DuckDB and retain SQL, software versions and parameters.

2. **Reconcile follow-ups across quarters.** Apply FDA deletion lists through the cutoff. For modern FAERS, retain one record per `CASEID` across all included quarters before filtering on drugs or events. Select the highest numeric `CASEVERSION`, breaking ties by latest `FDA_DT` then highest numeric `PRIMARYID`. Flag missing keys or conflicting versions for review. Document any legacy schema separately. Join related tables only on retained report identifiers and link indications to drugs by report and drug sequence. Reconcile deleted, superseded, unresolved and retained records. Flag possible duplicates across case IDs without silently merging them.

3. **Normalize the analysis terms.** Preserve raw drug names, map brands and salts to active ingredients, and document how combination products and suspect roles are handled. Map reactions and indications separately to versioned MedDRA Preferred Terms (PTs). Retain mapping versions, ambiguous terms and exclusions. Define disease cohorts from indications and record overlap. Count each retained case once per ingredient–event pair regardless of repeated rows.

4. **Screen and verify disproportionality.** For each pair, assign every eligible case to one cell using the same exposure and event rules throughout the comparison.

   | Report group | Event recorded | Event absent from report |
   | --- | ---: | ---: |
   | Target drug under the specified role rule | a | b |
   | Eligible comparator without the target drug | c | d |

   Require nonnegative integer cells and verify that `a+b+c+d` equals the eligible case count. Calculate the reporting odds ratio `ROR = (a*d)/(b*c)` and proportional reporting ratio `PRR = [a/(a+b)]/[c/(c+d)]`. Report interval estimates and the method used. Flag sparse cells and undefined estimates. Disclose any prespecified continuity correction alongside the raw counts.

   For the empirical Bayes geometric mean (EBGM), use a validated implementation with a documented reference population, expected counts, stratification, prior fit and uncertainty bounds. Mark EBGM unavailable if the model inputs are missing. Never substitute a raw observed-to-expected ratio. Record which screening rules fired and how results change under the planned sensitivity analyses.

5. **Profile six dimensions for each candidate.** Record the observation, comparison, missing data and plausible alternative explanation for each dimension.

   | Dimension | Investigation |
   | --- | --- |
   | Temporal reporting | Compare quarterly counts and reporting proportions with changes in publicity or labeling. Distinguish report dates from event onset. |
   | Therapeutic class | Repeat the comparison for peer ingredients under the same eligibility rules. |
   | Disease context | Check whether the malignancy or its complications could explain the event. |
   | Comedications | Identify common co-reported therapies and repeat the analysis with and without relevant regimen partners. |
   | Patient severity | Summarize available baseline severity indicators separately from reported serious outcomes. Flag unavailable staging data. |
   | FDA labeling | Check the applicable product label as of the cutoff. Record the revision, section, URL and whether the wording matches the event. |

6. **Separate investigation from evidence assessment.** In the first agent role, turn the counts and profile into a core drug–event question and distinct contextual claims. In the second role, search PubMed and ClinicalTrials.gov using ingredient, event and disease synonyms. Search the pair alone before adding disease or regimen restrictions. Use only public search terms. Log exact queries, filters, search dates and selection reasons.

   For each claim, inspect the underlying record and capture the PMID or NCT identifier, link, study design, population, treatment arms, relevant result and table or section. Distinguish posted results from planned outcomes and avoid counting a publication and its registered trial as independent studies. Classify evidence as supportive, conflicting, inconclusive or unavailable. A search with no eligible results leaves the question open.

7. **Validate and route for expert review.** Recompute counts and ratios from the retained cases. Check that every cited identifier resolves to the stated record and that each claim matches the population, intervention and result. Return only failed items for targeted correction, log changes and rerun checks. Mark unresolved items incomplete. Prioritize by clinical seriousness, robustness across comparisons, labeling gaps and evidence quality. Explain each priority independently of ratio magnitude. Require documented expert review of every prioritized signal before escalation or closure.

**Worked example in multiple myeloma**

For an illustrative lenalidomide–neutropenia investigation, restrict the primary analysis to reports with a multiple myeloma indication and an identifiable primary suspect. Count reports naming lenalidomide as primary suspect against reports naming other primary suspects with no lenalidomide in any role. Exclude and tally reports listing lenalidomide only in other roles. Use the reaction PT `Neutropenia` and repeat the analysis by dexamethasone co-reporting status.

Search PubMed for `lenalidomide AND neutropenia`, then add `AND "multiple myeloma"`. Check corresponding trial arms and adverse event tables on ClinicalTrials.gov. If a study reports neutropenia only for a combination regimen, record that finding under regimen context and leave the individual drug contribution unresolved. Send the counts, sensitivity results and competing explanations to the expert reviewer.

## Inputs / Outputs

**Inputs**

- FAERS quarterly extracts and release documentation, or a prepared case dataset with provenance. For an audit of supplied results, obtain the cell counts, population definitions and analysis settings.
- Study window, drug and event lists, indication criteria, role and comparator rules, terminology mappings and screening plan.
- Access to dated FDA labels, PubMed records and ClinicalTrials.gov results, or supplied copies with identifiers.

**Outputs**

- A release manifest, reproducible query and parameter record, case reconciliation and terminology mapping log.
- A signal table keyed by cohort, ingredient, event and comparator with raw cells, estimates, bounds, screening decisions, sensitivity results and validation status.
- A six-dimension profile and claim-level evidence table for each investigated pair, including source links, limitations and unresolved questions.
- A review queue with priority rationale, pending or completed expert review, disposition and date. State the scope completed and list missing inputs or unfinished checks. If only aggregate counts are available, mark case deduplication and source-level verification unverified.

## References

- [Scalable Deterministic and Agentic Investigation of FAERS Pharmacovigilance Safety Signals in Hematologic Cancers, arXiv:2612.41316v1](http://arxiv.org/abs/2612.41316v1)
- [FAERS Agentic Investigation research code](https://github.com/hosseinsholehrasa/FAERS-Agentic-Investigation)
- [FDA quarterly data files](https://www.fda.gov/drugs/fda-adverse-event-monitoring-system-aems/fda-adverse-event-monitoring-system-aems-latest-quarterly-data-files) and [FAERS extract documentation](https://www.fda.gov/drugs/fda-adverse-event-monitoring-system-aems/faers-quarterly-data-files-documentation)
- [FDA guidance on interpreting spontaneous reports](https://open.fda.gov/apis/drug/event/) and [empirical Bayesian signal detection](https://www.fda.gov/science-research/data-mining/data-mining-center-biologics-evaluation-and-research)
