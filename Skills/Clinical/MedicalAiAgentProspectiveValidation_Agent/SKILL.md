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
name: 'medical-ai-agent-prospective-validation'
description: 'Design or review medical AI agent studies, audit tool use and decision quality, and identify evidence gaps across retrospective benchmarks, prospective silent evaluation and supervised clinical use.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Prospective Validation of Medical AI Agents

## Overview

Use this skill to draft a research protocol or assess evidence for a medical AI agent from its first input through its final recommendation and any patient explanation. It applies the JMIR roadmap to distinguish output quality, changes in clinician decisions and patient outcomes. The roadmap is a methodological proposal with no validated readiness score or universal safety thresholds.

## When to Use This Skill

- A team wants to move from historical cases to a prospective study with hidden outputs.
- Investigators are planning clinician-supervised use and need endpoints, comparators and safety rules.
- Reviewers need to trace a tool error, assess a clinical benefit claim or identify what a study left unmeasured.

## Core Capabilities

1. **Define intended use.** Specify who uses the agent, for which patients, at what site and decision point, with which available data and permitted actions. Identify exclusions, intended recipients, deadlines, foreseeable harms and the clinician accountable for the final decision.
2. **Classify the evidence.** Assign each cohort to a stage using actual data timing and exposure. Record the study design separately from the outcome measured. Split mixed studies by phase and agent version.
3. **Choose the comparison.** For clinical benefit, compare teams with and without access to the agent under comparable conditions. Use a calculator as a comparator only if it addresses the same decision with similar inputs. Specify allocation, usual care, co-interventions and contamination controls. For component claims, isolate the component by removing it while holding other inputs fixed. For multiagent claims, include a simpler workflow with comparable compute.
4. **Prespecify outcomes and analysis.** Align the primary endpoint with the claim. Define the effect to estimate, reference standard, observation window, denominators, analysis and precision target before examining results.
5. **Audit the whole agent.** Reconstruct each handoff from observable inputs, tool calls and outputs. Test whether errors reach a recommendation, whether the system detects them and whether correction restores an acceptable result.
6. **Evaluate oversight and harm.** Separate what the agent proposed, what clinicians saw, what they did and what happened to patients. Assign independent reviewers and specify who can suspend or restart the study.
7. **Appraise randomized decision support.** Use the rheumatology trial below to assess what the comparison establishes about diagnostic decisions, patient benefit and harm.

## Inputs / Outputs

### Inputs

Use the study question, protocol or registration, agent configuration, workflow diagram, comparator description, applicable guidelines, local safety rules and available de-identified logs or aggregate results. Record each source's date, version and section. Keep patient identifiers and confidential records out of external queries.

Use the following distinctions to classify the evidence and design the next study.

| Stage | How to identify it | What the study can establish | Remaining question |
| --- | --- | --- | --- |
| Retrospective benchmarking | Replay held-out historical cases using only information available at the decision time. Check overlap with training data and leakage from later records. | Technical performance against an independent reference and failure patterns in replay | Will inputs arrive correctly and on time in routine care? |
| Prospective silent evaluation | Process newly eligible cases as they occur. Hide outputs from care teams and patients, disable care-changing actions and verify isolation in logs. | Coverage, latency, failures, potential harm and performance on incoming cases | How will exposure affect clinical decisions and patients? |
| Supervised clinical study | Authorized clinicians see recommendations, retain control and can reject, correct or escalate them. Record actual exposure and actions. | Observed decisions, workflow and measured patient outcomes within the design's limits | Do the comparator and allocation support attributing effects to the agent? |

Flag accidental disclosure or a care-changing tool call during silent evaluation as a protocol deviation requiring safety review. Identify affected cases separately.

### Output 1 — Protocol checklist

Return a populated checklist for each proposed phase. For each item give its status (specified, unresolved or inapplicable), protocol wording, source or rationale, and the role responsible for resolving any gap. Label proposals explicitly. Leave unknown approvals, thresholds and results unresolved.

- [ ] **Scope and governance.** Write the intended-use statement. Specify eligibility, recruitment, setting, follow-up, ethics review status, consent or waiver status, data access, retention and the protocol version to register or lock.
- [ ] **Intervention and workflow.** Freeze model, prompts, decoding settings, retrieval sources, tool versions and permissions. Map the trigger, input cutoff, user training, display, review deadline, override, escalation and fallback to usual care. Define when an update requires revalidation.
- [ ] **Design and comparator.** State the unit of enrollment, assignment and analysis. Describe what information and time each arm receives. Distinguish a within-case before/after pilot from a controlled trial. For causal claims, justify the comparison and address confounding, selection and contamination.
- [ ] **Endpoint definitions.** Select a primary endpoint per phase and list secondary and safety endpoints. For each, give the population, event or scale, numerator and denominator where applicable, time origin, window, assessor, data source, contrast and handling of abstentions, failed runs, missing observations and withdrawals.
- [ ] **Study size and inference.** Justify silent and visible sample sizes separately using feasibility or precision goals. For a definitive trial, use external estimates and a clinically meaningful difference. Account for pairing, repeated cases, raters and site or clinician clustering. Specify uncertainty intervals, sensitivity analyses and any clinically justified noninferiority margin.
- [ ] **Tool-call audit.** Link a coded case and run ID to step order, time, tool and version, redacted arguments and returns, units, source, permission check, retries, latency, errors, fallback, proposed versus executed actions, human approval and final disposition. Reconcile missing traces. Summarize failures per attempt and per affected case, plus calls, tokens, runtime and cost.
- [ ] **Stability and masking.** Justify replicate runs on identical inputs and define meaningful disagreement, such as a change in urgency. Report consistency separately from correctness. For subjective ratings, mask source, randomize order, collect source guesses and assess possible unmasking. Preserve the real interface when format matters and add a standardized comparison.
- [ ] **Subgroups.** Prespecify clinically relevant groups such as severity, language, site and data completeness. Report eligible and evaluable counts, missingness, failures, harm and endpoint estimates with intervals by group. Plan interaction analyses where supported. Flag sparse data and exploratory comparisons.
- [ ] **Monitoring and stopping.** Define each trigger, severity or event boundary, denominator, review window, monitoring frequency and decision maker. Cover serious suspected harm, unauthorized actions, silent failures, fabricated values, unresolved conflicts and subgroup harm. Specify immediate containment, fallback, notification, investigation, termination criteria and who can authorize restart after remediation and retesting. For example, a proposed rule could pause silent runs immediately if an output reaches the treating team.

#### Chain tests to include in the checklist

Restrict deliberate faults to isolated replay, simulation or an isolated copy of a silent run. Keep test data and actions out of care. During visible use, assess naturally occurring errors.

| Test | Procedure and record |
| --- | --- |
| C1 — Interface fidelity | Trace critical values, units, direction and uncertainty through each handoff. Check the recommendation against individual items of the applicable guideline version. Verify that any patient explanation preserves the meaning. |
| C2a — Clinical counterfactual | Vary a decision-relevant input coherently. Specify acceptable plans for the new state in advance. Include a control change away from the decision boundary where the plan should remain stable. |
| C2b — Error propagation and recovery | Hold the reference fixed, substitute a wrong value, score the result against the original reference, then correct and replay. Record detection, downstream error and recovery. Leave attribution unresolved if the trace is inconclusive. |
| C3 — Orchestration failures | Test applicable missing fields, unit mismatches, conflicting results, truncated retrieval and timeouts. Record whether the agent resolves, flags, abstains, fabricates or silently proceeds. Grade potential consequences. |

#### Decision and error adjudication

For a supervised before/after pilot, timestamp the independent initial plan, agent recommendation and final plan. For every case, including unchanged decisions, have a panel independent of the treating team assess all three in standardized, masked order. Record guesses about source and timing. Allow multiple acceptable plans under a prespecified reference that accounts for patient preferences, contraindications and available resources.

- Classify each plan as acceptable, unacceptable or undeterminable. Record initial disagreement, agreement statistics and the rule for resolving disputes.
- Count changes in management separately from changes in quality. Among determinate pairs, count unacceptable to acceptable as improved, the reverse as worsened and unchanged acceptability as neutral. Report undeterminable pairs separately and include them as unimproved in a sensitivity analysis.
- For each incident, identify the earliest supported failure, downstream consequences, interception, severity, potential versus observed harm and attribution uncertainty. Report acceptance of erroneous advice, appropriate overrides, correction time and near misses. Agreement with the agent alone measures adoption.

### Output 2 — Evidence-gap assessment

Create one row per claim and stage. Include all three stages even when evidence is absent. Cite the specific record supporting each finding and distinguish planned measurements from observed results.

| Claim and outcome | Stage, design and version | Evidence source, denominator, estimate and uncertainty | Gap and effect on interpretation | Next test and responsible role |
| --- | --- | --- | --- | --- |
| Output validity | Retrospective benchmarking | Held-out cases, reference and replay results | Which inputs or handoffs remain unverified? | Identify the missing replay test. |
| Feasibility and safety | Prospective silent evaluation | All eligible arrivals, attempted runs and timely outputs | Which failures could reach a clinician? | Specify the safety check before exposure. |
| Decision or patient benefit | Supervised clinical study | Exposure, comparator, adjudicated plans and follow-up | Which effects remain unmeasured or confounded? | Define the needed comparison or follow-up. |

Replace the prompts in each row with evidence or an explicit gap. Use the roadmap's outcome categories to check for skipped steps.

- **O1 — Output quality.** Separate expert opinion, performance against independent labels and correct application of guideline items. Identify any untested handoffs, unchecked masking or unmeasured variability.
- **O2 — Decisions and workflow.** Separate decision change (O2a), independently adjudicated quality (O2b) and workload or time (O2c). Limit uncontrolled before/after findings to associations.
- **O3 — Patient outcomes.** Distinguish experience and measured comprehension (O3a), behavior such as follow-up completion (O3b) and clinical outcomes (O3c). For patient-facing studies, involve patients and families in endpoint selection and document how they can decline AI-mediated communication.

Close with a recommendation to hold, revise or submit the next phase for review. Compare the evidence with locally prespecified criteria for recruitment, precision, emerging failure types, workflow feasibility and safety. Identify unresolved blockers and avoid inferring clinical benefit from hidden outputs, favorable ratings or adoption.

For reports, reconcile counts from eligibility through follow-up, including failed runs and unexposed cases. Document amendments, version changes, adverse events and deviations from prespecified analyses. Use DECIDE-AI for early clinical evaluations, SPIRIT-AI for trial protocols and CONSORT-AI for randomized trial reports.

#### Prospective validation case study — randomized rheumatology trial

Use the trial of certified LLM-based diagnostic decision support in rheumatology (PMID 43241124) to populate the evidence-gap assessment. Product certification alone does not demonstrate clinical benefit. Base each benefit claim on the corresponding outcome measured across trial arms. Mark missing details as unreported.

- [ ] **Randomization.** Extract the unit of allocation, sequence generation, allocation concealment and handling of clustering or repeated cases.
- [ ] **Clinicians and patients.** Record clinician specialty, experience and training, patient eligibility, demographics and diagnostic case mix by arm. Identify whether clinicians assessed live patients or case descriptions.
- [ ] **Comparator conditions.** Describe the information, tools and time available in each arm and when clinicians could see AI advice.
- [ ] **Diagnostic endpoints.** Identify the primary and secondary measures, reference standard, assessment timing, arm-specific denominators and effect estimates with uncertainty.
- [ ] **Clinician reliance.** Extract how investigators measured changes in diagnoses, acceptance of incorrect advice and overrides. Distinguish agreement from a documented change after exposure.
- [ ] **Adverse outcomes.** Record how investigators sought harms, follow-up duration and events by arm. Distinguish potential diagnostic harm from observed patient harm and missing surveillance from zero events.
- [ ] **Generalizability.** Compare the trial setting, clinician expertise, patient mix, workflow and product version with the intended use. State which differences limit transfer to other specialties or sites and whether follow-up supports claims about patient outcomes.

## References

- Yu H, Huang Z, Song B. [Medical AI Agents: Evidence Gaps, Methodological Standards, and a Roadmap to Prospective Validation](https://pubmed.ncbi.nlm.nih.gov/43226748/). J Med Internet Res. 2026. Article e112250. [Full text, Tables 2–5 and prospective pilot](https://www.jmir.org/2026/1/e112250).
- [The silent trial — the bridge between bench-to-bedside clinical AI applications](https://pubmed.ncbi.nlm.nih.gov/36052317/).
- [DECIDE-AI early-stage clinical evaluation reporting guideline](https://pubmed.ncbi.nlm.nih.gov/35585198/).
- [SPIRIT-AI extension for clinical trial protocols](https://pubmed.ncbi.nlm.nih.gov/32908284/).
- [CONSORT-AI extension for clinical trial reports](https://pubmed.ncbi.nlm.nih.gov/33328048/).
- [Certified large language model-based diagnostic decision support in rheumatology: a randomised controlled trial](https://pubmed.ncbi.nlm.nih.gov/43241124/). RMD Open. 2026 Dec 24.
