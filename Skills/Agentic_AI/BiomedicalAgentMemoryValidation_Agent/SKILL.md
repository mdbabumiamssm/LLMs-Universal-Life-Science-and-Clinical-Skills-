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
name: 'biomedical-agent-memory-validation'
description: 'Record evidence behind biomedical analysis decisions, revise agent memories as delayed feedback arrives, and test whether reuse improves performance on held-out projects with a fixed model.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Biomedical Agent Memory and Continual Validation

## Overview

Use external memory to carry methodological lessons across biomedical projects while keeping the language model fixed. Because confirmation can arrive long after an analysis, track the evidence for each finding separately from the measured benefit of reusing a method.

## When to Use This Skill

- An analysis reveals a choice, failure mode, or diagnostic check worth revisiting.
- A new project resembles one in memory, but its population, assay, or endpoint differs.
- A replication, correction, or expert review supports or challenges an earlier decision.
- A team needs to determine whether accumulated memory improves work on unseen projects.

## Core Capabilities

1. **Record the decision and its evidence.** Capture the question, alternatives, chosen method, rationale, expected effect, observed result, and a precise source location such as a run ID and table row. Give each claim a stable ID and version. Store approved references to restricted data and omit patient identifiers.

2. **Distill a reusable rule.** Write the conditions under which the method applies, the action to take, a check for success, and a reason to abstain. Keep the study result in a separate linked record. For example, a reversal caused by swapped reference groups suggests checking contrast orientation before comparing cohorts. The original direction of change remains specific to that study.

3. **Grade evidence before retrieval.** Assign a status from the table below. Record confidence as low, moderate, or high with a reason based on independence, precision, bias, and consistency. Record what evidence would change the assessment and when to review it. Missing feedback leaves the claim unresolved. Repeated retrieval adds no evidence.

   | Status | Evidence and permitted use |
   | --- | --- |
   | Provisional | Initial observation or same-data rerun. Use only to suggest a check or hypothesis. |
   | Independently validated | Independent evidence meets a criterion set before review. Reuse only within the tested scope. |
   | Disputed | Credible conflicting evidence remains unresolved. Suspend routine retrieval and preserve both accounts for review. |
   | Retired | The claim was invalidated or superseded. Exclude it from active retrieval and retain its history. |

   For a finding, check that the validation cohort is independent and the endpoint, contrast, and analysis are comparable. For a method, test its stated benefit on independent tasks with a suitable comparator. A gain for the full memory collection cannot validate an individual rule. Expert preference alone cannot confirm a biological effect.

4. **Reconcile delayed evidence.** Link each new result to the exact version it tests. Check participant overlap, shared upstream data, outcome definitions, coding direction, and uncertainty before interpreting disagreement. Distinguish an imprecise estimate from a clear reversal. Append the date, evidence, previous and new status, confidence change, and rationale. If context explains a conflict, supersede the broad rule with a narrower version and reassess its support. Flag dependent analyses for review.

5. **Protect held-out projects.** Before tuning memory, reserve entire projects and group related cohorts, samples, and task variants together. Freeze the memory snapshot, retrieval settings, evaluation rubric, and eligibility rules. Compare practice data, indexed records, and retrieved text against held-out material using dataset lineage, approved overlap checks, hashes, and near-duplicate review. Look for answer keys, prior solutions, and outcome summaries. Quarantine suspect pairs, log exclusions, and report any overlap that could not be checked.

6. **Run a paired comparison.** Start each task in fresh sessions with memory disabled in one arm and the frozen snapshot available in the other. Match model version, base prompt, inputs, tools, budgets, and seed schedule. Isolate caches and disable memory writes. Use the same prespecified metric or blinded rubric in both arms. Log retrieved record versions, failures, and missing scores. Keep evaluation feedback out of memory until scoring is complete.

7. **Assess improvement across projects.** Orient scores so higher is better, then subtract the memory-free score from the memory-enabled score for each pair. Report both scores, paired differences, regressions, and eligible and excluded counts by project. Average within projects before taking an equal-weight project mean. Assess uncertainty across independent projects, keeping related tasks together. With sparse evidence, show individual differences and mark generalization uncertain. Once outcomes guide revisions, reserve fresh projects for the next evaluation.

## Inputs / Outputs

### Inputs

- Analysis records, source locations, dataset versions, cohort definitions, and any existing memory history.
- Available independent results, review notes, validation criteria, and outstanding feedback.
- For evaluation, a project split, frozen memory snapshot, model and tool configuration, scoring plan, and paired runs or access to execute them.

### Outputs

- **Versioned memory ledger** with claim IDs, scope, linked decisions and evidence, status, confidence rationale, review triggers, and supersession links.
- **Reproducibility record** with data and split identifiers, code revision, environment and tool versions, model settings, prompts, seeds, snapshot ID, retrieval log, and output locations for each run.
- **Validation report** with contamination checks, exclusions, paired results, uncertainty, unresolved conflicts, and a decision on which memories to reuse, restrict, or retire.

Within 15 minutes, return the records supported by available evidence. Mark unrun checks as pending and identify the missing inputs. Before reporting improvement, verify that each included pair has traceable scores, matching conditions, and a documented contamination review. If these checks fail, withhold the improvement claim.

## References

- [Memory-Enabled AI Agents Achieve Continual Improvement in Biomedical Science](http://arxiv.org/abs/2612.24873v1) (arXiv preprint, version 1).
