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
name: 'medlean-formal-care-plan-verification'
description: 'Audit oncology care plans against explicit guideline assumptions using a MedLean-informed research workflow for missing prerequisites, mandatory duties, and traceable formal verification.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# MedLean Formal Care Plan Verification

## Overview

Use this research workflow to connect language-model extraction of oncology facts and proposed care plans with guideline-based formal auditing. MedLean combines an offline Lean 4 compiler and Z3 auditor with an online verifier to expose missing evidence, contraindications, and omitted duties. Formal consistency with encoded rules does not establish clinical correctness, extraction accuracy, guideline completeness, or benefit for an individual patient.

## When to Use This Skill

- Designing or reviewing a formal audit of an oncology care-plan draft.
- Investigating whether missing tests were incorrectly interpreted as negative findings.
- Checking required clinical duties that a proposed plan may omit.
- Reviewing guideline assumptions, contradictions, or changes before encoding them.
- Preparing reproducible verification reports for research and qualified clinical review.

## Core Capabilities

1. **Review the complete framework before implementation.** Read the full paper, including definitions, compiler, verifier, experiments, limitations, and appendices; inspect available implementation artifacts before adapting them. Record what was actually reviewed and any unavailable code or proof artifacts. If the full framework cannot be reviewed, return a design-only report and defer implementation claims. The paper evaluates structured synthetic cases; do not infer validation of raw clinical-note extraction. See the [full framework](https://arxiv.org/html/2612.06157v1).

2. **Define a bounded research audit.** Select a guideline edition, clinical domain, case snapshot, and explicit consultation questions. Treat the following reporting and validation procedures as this skill's operational recommendations, not claims of additional MedLean functionality. For a 15-minute run, use an existing reviewed rule bundle and a small case; if dependencies or review are incomplete, produce an explicit blocked or partial report rather than claiming certification.

3. **Make assumptions inspectable.** Maintain an assumption register with an identifier, source location, interpretation, applicability, and unresolved questions. For every candidate rule, preserve the source edition and page, clinical scope, prerequisites, exclusions, governed action, duty designation, and any alternative pathway relationship. Have ambiguous language and duty designations reviewed before execution. Track unencoded material and unresolved guideline disagreements; do not silently choose the most permissive interpretation or combine editions.

4. **Preserve evidence uncertainty.** Distinguish documented positive, documented negative, and unknown facts. Attach evidence locations, dates, and normalization decisions to each extracted fact. Keep conflicting records unresolved until reconciled; never invent a result to make a plan pass. Record proposed actions separately from requested evidence, and flag unmapped terms for review.

5. **Audit rules before case use.** When a reviewed implementation is available, execute its documented build, proof checks, and static audits. Retain commands, versions, exit statuses, counterexamples, and coverage boundaries. Investigate unreachable conditions, incompatible obligations, missing-evidence leaks, and discrepancies between symbolic and executable behavior. A solver timeout or unknown result is inconclusive. Successful tests do not substitute for checked proofs, and a satisfiable rule library alone does not certify a plan.

6. **Check the whole care plan.** Evaluate the active library, including duties absent from the draft. Preserve the distinction between approved, blocked, deferred, and inapplicable rule results; use the reviewed implementation's action aggregation and alternative-pathway semantics. Report unsafe actions, blind releases, omitted duties, and missing or extraneous checks separately. Require explicit consultation-target judgments so conservative omission is visible. These distinctions follow the [verification definitions and methodology](https://arxiv.org/html/2612.06157v1).

7. **Revise and recheck with traceability.** Translate findings into concrete proposed edits with evidence and rule identifiers. Keep the original draft and every revision distinguishable. Set a revision limit before execution; stop on persistent contradictions, absent evidence, or tool failure. Reaudit any changed plan, including a plan altered by a safety filter. Do not transfer a certificate between versions or treat removal of unsafe actions as proof that required care is complete.

8. **Communicate a scoped result.** Use `pass`, `fail`, `inconclusive`, or `not_run` for execution status. Reserve `pass` for a completed verifier run meeting its documented gate under the named inputs and rule bundle; report consultation accountability separately. Label manual reasoning as a preliminary audit. State unresolved assumptions and coverage gaps alongside findings, and require qualified clinical review before any patient-care use. Never convert a formal result into autonomous treatment authorization.

## Inputs / Outputs

**Inputs**

- Full source paper and any available implementation documentation, proof sources, and toolchain manifest.
- Authorized guideline material with edition, section, page, and an explicit scope of coverage.
- A synthetic or appropriately de-identified case with evidence provenance and dates.
- A structured proposed plan, requested checks, and consultation targets.
- A reviewed rule bundle and executable verifier when formal execution is requested; otherwise specify design-only mode.

**Outputs**

- Framework-review record and assumption register, including unresolved interpretation decisions.
- Evidence map and rule-to-guideline traceability table.
- Audit findings with case ID, plan version, rule ID, action or duty, evidence state, source location, result, and proposed resolution.
- Execution record identifying tool versions, rule/input fingerprints, commands actually run, proof/build status, solver outcomes, and available logs.
- Separate whole-plan and consultation results, revision history, unverified areas, and clinical-review questions.

Use this compact report structure:

```text
Mode: design-only | preliminary audit | executed verification
Scope: case snapshot, plan version, guideline edition, rule bundle
Framework review: reviewed materials and missing artifacts
Assumptions and evidence gaps: identifiers and source locations
Execution: completed checks, failures, unknowns, or not_run
Findings: rule/action/duty, evidence, outcome, proposed resolution
Whole-plan result: pass | fail | inconclusive | not_run
Consultation result: pass | fail | inconclusive | not_run
Coverage: encoded, unresolved, and excluded material
Revisions: changes and subsequent verification outcomes
Interpretation: consistency with specified encoded rules only
Clinical review: unresolved questions requiring expert assessment
```

A valid workflow output accounts for missing inputs and unsuccessful execution explicitly. The 15-minute target concerns producing this bounded research report; it does not promise full guideline compilation, a completed proof development, or clinical certification within that time.

## References

- [MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs](http://arxiv.org/abs/2612.06157v1), Zhihao Tang, Chao Li, and Jun Zhao, arXiv:2612.06157v1, submitted December 3, 2026. Source finding; [full text with methodology, limitations, and appendices](https://arxiv.org/html/2612.06157v1).
