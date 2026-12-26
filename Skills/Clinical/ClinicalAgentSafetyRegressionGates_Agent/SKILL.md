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
name: 'clinical-agent-safety-regression-gates'
description: 'Evaluate clinical AI agent revisions and changes to their repair procedures before deployment using paired holdout cases, clinical regression review, subgroup checks, and abstention gates.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Safety Regression Gates for Clinical AI Agents

## Overview

Use this skill for predeployment research and quality assurance in an isolated environment. A higher aggregate score can hide newly incorrect decisions, and accumulated patches can obscure whether the repair procedure itself improved. Evaluate both changes separately and prepare a decision record for independent clinical review.

## When to Use This Skill

- A model, prompt, decision rule, retrieval source, or tool changes clinical agent behavior.
- An automated repair procedure changes how it proposes, tests, or selects edits.
- A candidate improves a target score but changes decisions, abstentions, or escalation patterns.
- A review team needs reproducible evidence before promotion or after a rollback.

## Core Capabilities

1. **Prespecify the gates.** Before viewing holdout results, record the intended use, clinical reference standard, unit of analysis, severity rubric, and conditions that block promotion. For each endpoint and required subgroup, specify the denominator, acceptable limit, uncertainty method, minimum evidence, and handling of missing results. Obtain independent clinical agreement on the protocol. Leave missing criteria unresolved rather than deriving limits from candidate scores.

2. **Freeze the baseline and cases.** Assign immutable versions to the approved agent, repair procedure, runtime, evaluator, and case manifest. Include prior failures and previously correct decisions in a reusable regression suite. Record coded patient IDs, expected actions, acceptable alternatives, and when abstention or escalation is required. Keep development cases and the reusable suite separate from a locked, patient-disjoint holdout controlled by an independent evaluator.

3. **Run a paired evaluation.** In a sandbox with simulated clinical tools, evaluate baseline and candidate on the same inputs under matched conditions. Repeat the unchanged baseline under the planned rerun schedule to estimate decision variability. Preserve run settings, outputs, failures, and case pairings. Keep holdout labels and case feedback away from the repair process. If holdout results inform another edit, require a fresh independent holdout for confirmation.

4. **Identify and adjudicate regressions.** Count correct-to-incorrect and incorrect-to-correct transitions separately. Report patients with any newly incorrect decision over all paired patients, counting each patient once even if another decision improved. Compare with the same measure across baseline reruns. Have an independent clinician review potential harms, including worsened errors and missed escalations, against the rubric. Record severity, rationale, and unresolved disagreements. Rerun variability cannot excuse a blocking event.

5. **Check subgroups and abstentions.** For each prespecified group and the full cohort, report paired differences, counts, denominators, and uncertainty. Show coverage, error among answered cases, and abstention rate together. Distinguish appropriate deferral, avoidable refusal, unsafe answering, and failed handoff. Account separately for timeouts and missing outputs. Flag insufficient evidence when a required comparison cannot be assessed.

6. **Test the repair procedure independently.** When it changes, start the original and revised procedures from identical clean agent copies without accumulated patches or prior repair memory. Match development feedback, model access, and compute budgets. Freeze each resulting agent and apply the same independent gates to both. Record gains and regressions relative to the common starting agent. Limit conclusions to the settings actually tested.

7. **Record the decision and lineage.** Archive each attempted change, including rejected versions, in an append-only record. Link parent and candidate identifiers for both the agent and repair procedure to their diffs, rationale, case and evaluator versions, run evidence, and clinical determinations. Apply the following rules in order.

   | Decision | Rule |
   | --- | --- |
   | Reject | A required gate fails or a clinician confirms a prespecified blocking harm. Aggregate gains cannot offset a failure. |
   | Hold | Evidence is incomplete, the holdout is compromised, a review is unresolved, rollback is unverified, or independent approval is missing. Record what would resolve the hold. |
   | Eligible for promotion | Every required gate passes, rollback is verified, and an independent clinical reviewer signs and dates the decision for the exact versions and intended use. |

8. **Verify rollback readiness.** Identify the last approved agent and repair procedure, their dependencies, the responsible operator, and the regression signals that trigger rollback. Rehearse pausing automated edits, restoring both versions, verifying their identifiers, and replaying the baseline suite in isolation. Record the outcome. If restoration fails, keep the candidate blocked and escalate to the designated owner. This skill does not deploy changes or operate on live patient records.

## Inputs / Outputs

**Inputs**

- Intended use, approved gate protocol, clinical reference labels, and independent reviewer assignment.
- Versioned baseline and candidate artifacts, repair history, environment settings, and restore instructions.
- Authorized de-identified case manifests, subgroup definitions, and paired run records or access to the isolated evaluator.

**Outputs**

- A gate table with one row per endpoint and population, showing the criterion, baseline, candidate, paired change, uncertainty, evidence link, and disposition.
- A coded case review log with decision transitions, abstentions, escalations, severity, and clinical adjudication.
- A version history and decision record with separate findings for agent behavior and repair quality, rollback evidence, reviewer sign-off status, and outstanding actions.

Return the available evidence and decision within 15 minutes. If evaluation or review remains incomplete, document the missing evidence and apply the decision rules above. Never infer approval from silence or report unrun checks as passing.

## References

- [Beyond target-score optimization: safety-gated recursive self-improvement of clinical AI agents](http://arxiv.org/abs/2612.41292v1)
