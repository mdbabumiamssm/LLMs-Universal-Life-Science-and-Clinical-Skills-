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
name: 'braintrace-longitudinal-mri-agent-evaluation'
description: 'Evaluate vision-language models and tool-using agents on longitudinal brain MRI with BrainTRACE v2, comparing fixed slices, 3D volumes and specialist tools through finding-level report scoring and clinician review.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# BrainTRACE Longitudinal MRI Agent Evaluation

## Overview

Use BrainTRACE v2 to compare how models interpret the same patients’ brain MRI studies across visits, from initial triage through a written report. Scoring structured answers and report facts separately reveals whether correct observations carry through to the final account of disease progression. These research results cannot establish clinical safety or authorize deployment.

## When to Use This Skill

- Design or audit a longitudinal MRI evaluation spanning normal studies and multiple disease cohorts.
- Compare fixed 2D slices, a general 3D coding agent and the same agent equipped with BrainReader.
- Investigate which specialist tools affect interval-change judgments, missed findings or report contradictions.
- Prepare blinded clinician review of disagreements between generated reports and reference evidence.

## Core Capabilities

1. **Verify release and access.** On 2026-12-17, the official repository listed the task cards, public questions, scoring code and BrainReader as forthcoming. Recheck the repository before providing commands. Verify each required artifact, its version, documented entry point, dependencies and source-data permissions. MR-RATE images and reports require separate access. If components are missing, identify the affected comparisons and return a protocol or a clearly labeled local analysis. Reserve claims of reproduction for verified runs.

2. **Separate patients before development.** Preserve the published split when available. For a local study, group all visits, derived slices, volumes, questions and reports by pseudonymous patient key before assigning development and test sets. Check for duplicate studies across datasets and resolve any overlap before scoring. Freeze prompts, thresholds and tool choices on development cases. Tabulate patients and exclusions by source, disease and normal status.

3. **Build the visit timeline.** Order studies by acquisition time within each patient, designate the index visit and record the comparison visit for each interval. Resolve ambiguous dates or flag the comparison as ineligible. Check sequence availability, orientation, voxel spacing and alignment across visits. Show relative timing and only permitted prior reports. Keep future visits, the index report, reference masks, labels and identifying metadata outside the agent’s workspace.

4. **Pair the reading conditions.** Use the same model revision, patients, initial sequences, clinical context and task wording across conditions. Start each reading in a fresh session. Record rendering rules, decoding settings, time and token limits, tool calls, additional series and failures. Confirm image delivery on a development case before scoring.

   | Condition | Available evidence and actions |
   | --- | --- |
   | Fixed slices | Predetermined 2D panels from each visit, without interactive tools |
   | Base 3D agent | Corresponding volumes, a viewer, Python and a shell |
   | BrainReader | Base 3D access plus the 18-tool harness and guide covering 25 reading skills |

5. **Lock each reading stage.** Keep single-step questions separate from complete readings. For each complete reading, first freeze the Findings, Comparison and Impression sections together with structured findings, interval changes and diagnostic hypotheses. Next lock general answers and the working diagnosis. Only then reveal disease-specific questions, even after an incorrect diagnosis. Preserve every submission without retrospective edits.

6. **Isolate specialist contributions.** For exploratory ablations, remove one component at a time from the full condition, such as registration, segmentation, measurement, extra-series requests or the reading guide. Hold the remaining inputs and budgets fixed. Record dependent tools lost and any fallback behavior. Attribute the full-versus-base difference to the combined harness unless a controlled comparison isolates a component.

7. **Score structured answers and reports separately.** Apply task-card rules for exact choices, complete answer sets, measurement bands and the top-ranked diagnosis. Report first-reading accuracy separately from later stages. Count abstentions as incorrect. A reading with no submission receives no structured credit and fails the report.

   - Give the report judge only the frozen text and reference facts. For each fact, record the visit or interval, finding, side, change, criticality and supporting text. Mark the fact as correct, omitted or contradicted. Log claims outside reference coverage without penalty.
   - Check contradictions for reversed laterality, a missed main finding, an invented lesion or a reversal of normal and abnormal status. For example, reporting a known right-sided lesion as left-sided contradicts laterality. Omitting the side leaves that fact unstated.
   - Compute each report’s fraction of correctly stated critical facts, then average across reports. A pass requires every critical fact correct and zero severe errors. Report the pass count over all assigned readings.

8. **Adjudicate and compare.** Ask two clinicians blinded to model and condition to independently review disputed facts, severe errors and a sample of agreements against source evidence. Record initial judgments and agreement. Resolve differences by consensus or third review and flag any remaining disputes. Preserve automated scores alongside adjudicated results. Estimate paired differences and confidence intervals by resampling patients with all their visits and conditions together. Report denominators, missing data, timeouts and cohort limitations.

## Inputs / Outputs

**Inputs**

- Authorized, de-identified studies or a study manifest with patient keys, split, visit order, sequence inventory and permitted prior context.
- Task cards, protected reference facts with evidence and criticality, model and tool versions, evaluation budgets and any existing predictions or traces.

**Outputs**

- Within 15 minutes, return a readiness assessment with verified versions, missing resources, split and timeline checks, and a paired comparison plan. Mark checks lacking evidence as pending.
- For completed runs, return a per-patient score table, finding-level evidence and review log, paired estimates by condition and ablation, and a research summary. Identify any incomplete runs or pending clinician reviews explicitly.

## References

- [BrainTRACE v2: Benchmarking Vision-Language Models and Tool-Using Agents on Multi-Disease, Longitudinal Brain MRI](http://arxiv.org/abs/2612.27086v1)
- [Evaluation protocol and scoring, Appendix C](https://arxiv.org/html/2612.27086v1)
- [Official BrainTRACE v2 repository and BrainReader release status](https://github.com/lanqz7766/BrainTRACE-v2#release)
