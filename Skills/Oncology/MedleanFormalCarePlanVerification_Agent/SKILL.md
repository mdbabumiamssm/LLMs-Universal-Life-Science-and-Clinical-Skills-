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
description: 'Audit research oncology care plans using MedLean-inspired formal verification, explicit missing evidence, guideline provenance, mandatory-duty checks, and clinician review.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# MedLean Formal Care Plan Verification

## Overview

This research skill organizes oncology care-plan audits around MedLean's offline Lean 4 compilation and Z3 auditing stage and online verification kernel. It makes missing evidence and omitted duties explicit while tracing findings to guideline sources; guarantees apply only to the encoded rules and supplied facts, and clinical use requires clinician review.

## When to Use This Skill

- Review a proposed oncology plan for missing prerequisites, contraindications, or omitted mandatory actions.
- Prepare traceable guideline rules and structured patient facts for a formal verification experiment.
- Investigate approvals caused by treating unknown evidence as negative.
- Assess whether a plan addresses each requested consultation target, including deferred decisions.
- Reproduce a bounded research audit with available, authenticated implementation artifacts.

## Core Capabilities

1. **Establish evidence and implementation readiness.** Read the versioned paper and inspect any supplied repository, release, license, build instructions, and rule artifacts. No MedLean implementation link was identified in the inspected arXiv v1 text; availability remains unverified. Do not invent a repository, CLI, executable, or successful run. If artifacts are missing, produce an explicitly non-executable audit specification with certification marked `not_run`.

2. **Record guideline provenance.** For each proposed rule, capture a stable ID, guideline edition, section/page, applicability conditions, prerequisites, exclusions, governed action, mandatory-duty flag, and alternative-pathway grouping. Require lawful access to the underlying guideline. Keep ambiguous passages and uncovered requirements visible for clinical adjudication; never silently resolve conflicting recommendations or merge editions.

3. **Normalize patient evidence.** Build a fact ledger with canonical keys, confirmed true/false/unknown values, source passages, dates, and extraction-review status. Missing tests remain unknown. Quarantine conflicting, stale, or ambiguously mapped facts for review; an LLM inference is not a confirmed test result. Keep the proposed actions, requested checks, and consultation targets separately identifiable.

4. **Prepare and audit formal rules.** When a documented implementation is available, pin its commit, rule-library fingerprint, Lean/Z3 versions, and input hashes. Inspect build/proof results for unresolved placeholders or additional assumptions. Run the implementation's documented static audits and retain counterexamples. Review encoding errors separately from genuine guideline conflicts; a solver timeout or unknown result is inconclusive, not a pass.

5. **Verify the whole plan.** Use the implementation's rule and action semantics, preserving unknown evidence, alternative indications, and independent safety exclusions. Audit the entire active library to catch omitted duties. Report unsafe proposals, releases dependent on missing evidence, omitted duties, missing checks, and extraneous checks. Distinguish rule-level findings from action-level eligibility; one favorable rule alone must not justify release.

6. **Revise and review.** Translate findings into proposed action/check changes with rule and evidence links. Re-run after every change without inventing facts to obtain a pass. Use a bounded revision budget and stop at unresolved contradictions, tool failures, or the time limit. Re-audit the final returned plan and report consultation-target coverage separately from base certification. Present recommendations for clinician adjudication; this workflow does not issue prescriptions or treatment orders.

## Inputs / Outputs

**Required inputs:** a de-identified case or synthetic vignette; a draft plan; the intended cancer/pathway scope; accessible, versioned guideline evidence; and any consultation targets. Executable certification additionally requires an authenticated implementation, compatible toolchain, reviewed rule library, and validated structured inputs.

**Required output:** a compact audit report containing:

- Mode (`executed` or `specification_only`), source versions, execution evidence, and elapsed time.
- Fact ledger and unresolved evidence/extraction issues.
- Rule provenance and coverage gaps, including unresolved guideline conflicts.
- Findings keyed to action, rule, evidence, and proposed correction.
- Original and revised plan identifiers, final-plan verification status, and target-by-target disposition.
- Certification (`pass`, `fail`, `inconclusive`, or `not_run`), its exact scope, and clinician-review items. These are report labels, not claimed native API fields.

Aim to finish a bounded audit or explicit blocked-readiness report within 15 minutes. Missing artifacts or time exhaustion must yield a valid report rather than a fabricated certificate. Reserve `pass` for an actual successful verifier result on the identified final inputs; prose review alone cannot establish a machine-checked result.

**Evaluation boundary:** The paper reports 428 synthetic structured cases across four lung/gastric NCCN and CSCO guidelines. It does not establish performance on raw clinical records or patient outcomes, and reports no independent blinded oncologist review of the library and trajectories. Do not transfer its benchmark results to a new implementation, cancer type, guideline edition, or institution. See the versioned paper, especially its experimental setup and limitations.

## References

- [MedLean: A Modest Step Toward Reviving Formal Medical Verification as a Safety World Model in the Era of MLLMs — arXiv:2612.06157v1](http://arxiv.org/abs/2612.06157v1), Zhihao Tang, Chao Li, and Jun Zhao; supplied source finding, submitted December 3, 2026.
- [Versioned full text: methodology, experiments, and limitations](https://arxiv.org/html/2612.06157v1). Implementation availability was not established by the inspected text; cited third-party projects must not be mistaken for MedLean's implementation.
