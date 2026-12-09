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
name: 'pre-confirmation-pharmacovigilance-evaluation'
description: 'Evaluate pharmacovigilance signals using reporting cohorts frozen before label confirmation, consistent temporal comparisons, and traceable candidate provenance.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Pre-Confirmation Pharmacovigilance Evaluation

## Overview

Construct time-indexed drug-event cohorts and evaluate detection methods using features frozen before documented label-effective dates. The source finding identifies how post-confirmation reports can distort count-based and disproportionality comparisons; this skill turns that concern into an auditable evaluation protocol. Outputs prioritize hypotheses for investigation and do not establish causality or justify treatment changes.

## When to Use This Skill

- Auditing whether historical signal evaluations include reports unavailable before label confirmation.
- Comparing machine learning and disproportionality methods at the same historical cutoffs and review workload.
- Building retrospective cohorts with documented label-effective years or dates.
- Ranking unconfirmed drug-event pairs for subsequent expert investigation.
- Assessing whether an existing pharmacovigilance workflow already covers temporal leakage; an empty inventory means coverage is unknown.

## Core Capabilities

1. **Review full methods before implementation.** Retrieve the versioned paper and appendices before coding a reproduction or executing its models. Resolve cohort construction, label dating, feature definitions, temporal splits, comparator formulas, thresholds, and validation procedures; distinguish paper specifications from local adaptations. If full methods or essential details are unavailable, return a protocol and blocker list rather than inventing implementation details or claiming replication.

2. **Define a reproducible historical cohort.** Record source releases, reporting availability dates, case identifiers and versions, drug normalization, event vocabulary versions, exclusions, and deduplication rules. Retain only case versions available at each historical cutoff; do not let later follow-up information alter an earlier snapshot. Distinguish event onset, submission, receipt, and dataset availability dates and document which controls inclusion.

3. **Resolve label chronology with provenance.** Map each drug-event pair to the applicable product, jurisdiction, label version, evidence location, and documented effective date or year. Keep verified label evidence separate from proxy outcomes. Flag ambiguous mappings, conflicting dates, and missing chronology; exclude unresolved pairs from the primary pre-confirmation analysis and report their counts rather than assigning guessed dates.

4. **Freeze all features consistently.** For an evaluation snapshot at time T and a confirmed pair with label boundary L, include only reports available strictly before min(T, L). When reproducing the year-based protocol, set L to the start of the label-effective year and exclude that entire year and later reports. For an unconfirmed pair, use the prespecified snapshot boundary T; absence of confirmation is not evidence of safety. Recompute counts, denominators, background contingency cells, and derived statistics from the same eligible reporting universe for each cutoff, caching by cutoff where practical. Record the maximum contributing report date and assert that it precedes the boundary.

5. **Prevent non-tabular and training leakage.** Audit text inputs for later label statements, direct outcome disclosure, and future knowledge; document embedding model versions and limits to historical availability. Fit imputation, scaling, feature selection, and model tuning using training data only. Define chronological training, validation, and test windows and label ascertainment rules, keeping repeated pairs or related records from crossing splits in ways that invalidate the intended evaluation. A retrospective label-aligned analysis is not automatically a deployable prospective simulation; report these designs separately.

6. **Compare methods at matched workload.** Evaluate machine learning and requested disproportionality baselines on identical eligible pairs, observation windows, outcomes, and review budgets. Implement PRR, ASH, BCPNN, or NB-EBGM only from verified definitions and settings. Select hyperparameters and combination rules without test-set access, use a declared tie policy, and report recall at a fixed top-k or top-fraction workload alongside ROC-AUC and precision where outcomes support them. State prevalence, denominators, follow-up, random seeds, uncertainty estimation, and undefined metrics. Treat unconfirmed pairs as unresolved outcomes unless a justified proxy-negative design is explicitly declared.

7. **Audit temporal distortion and robustness.** Compare truncated and full-history features on the shared test-pair intersection, documenting exclusions and changed observation lengths. Where requested, evaluate removal of disproportionality features and prespecified hybrid strategies with the same splits and workload. Separate verified-label and proxy-ground-truth results, and assess sensitivity to uncertain dates and follow-up duration. Do not generalize the source findings into guaranteed performance or superiority on new data.

8. **Maintain a candidate evidence ledger.** For each ranked candidate, retain normalized pair identifiers, snapshot and cutoff, report counts, model/version, score and rank, feature provenance, label-search sources and date, outcome status, and unresolved limitations. Keep later confirmation evidence separate from information available at ranking time. Mark candidates as unvalidated signals and route them for independent pharmacovigilance review, including alternative explanations, duplicates, confounding by indication, and reporting biases; do not infer incidence or causal risk from spontaneous reporting counts.

9. **Deliver a bounded, honest evaluation.** Within the 15-minute workflow target, produce either a validated evaluation on ready inputs or a clearly labeled protocol/readiness report identifying missing data and unfinished computation. Do not describe incomplete model training or independent validation as completed. Report leakage checks, excluded records, unresolved chronology, and the precise scope of any results.

## Inputs / Outputs

**Inputs**

- Versioned reporting extracts with case/version identifiers, drug-event mappings, and usable reporting availability timestamps.
- Historical label evidence with product scope, effective chronology, source links, and verified versus proxy outcome status.
- Evaluation snapshot dates, observation period, temporal split policy, outcome ascertainment horizon, and review workload.
- Full paper methods and appendices, requested comparator specifications, model assets, text sources, and compute constraints.

**Outputs**

- A method-review record and cohort manifest documenting versions, date semantics, normalization, deduplication, exclusions, and missing evidence.
- A cutoff ledger and feature specification or computed feature table with pair IDs, snapshot boundaries, maximum contributing timestamps, and leakage-check results.
- A temporal evaluation report with common-cohort method comparisons, workload definitions, metric denominators, uncertainty, and verified/proxy results kept distinct.
- A candidate ledger containing traceable evidence and explicit unvalidated status, plus independent-review needs.
- A completion status: evaluated, protocol-only, or blocked, with outstanding requirements. Valid numerical results require passed cutoff checks, locked evaluation rules, and traceability from every ranked pair to its source snapshot.

## References

- [Emergent-Signal Detection and Novel-Candidate Generation for Pharmacovigilance, arXiv:2612.11576v1](http://arxiv.org/abs/2612.11576v1) — source finding; consult the full methods and appendices before implementation. Its reported results are study-specific, and independent validation of novel candidates remains future work.
