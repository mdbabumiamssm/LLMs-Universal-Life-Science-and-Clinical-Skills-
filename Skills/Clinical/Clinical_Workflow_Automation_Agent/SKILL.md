<!--
# COPYRIGHT NOTICE
# This file is part of the "Universal Biomedical Skills" project.
# Copyright (c) 2026 MD BABU MIA, PhD <md.babu.mia@mssm.edu>
# All Rights Reserved.
#
# This code is proprietary and confidential.
# Unauthorized copying of this file, via any medium is strictly prohibited.
#
# Provenance: Authenticated by MD BABU MIA

-->

---
name: clinical-workflow-automation
description: An autonomous agentic system for automating and streamlining clinical workflows and healthcare administrative tasks.
keywords:
  - clinical-workflow
  - healthcare-ai
  - automation
  - ehr-integration
measurable_outcome: Automate routine clinical documentation, scheduling, or data entry tasks to save clinical staff time by over 50%.
license: MIT
metadata:
  author: OpenSource Healthcare AI Community
  version: "1.0.0"
compatibility:
  - system: Python 3.9+
allowed-tools:
  - run_shell_command
  - python_repl
  - read_file
---

# Clinical Workflow Automation Agent

A specialized agent designed to streamline administrative and clinical workflows within healthcare settings. It uses LLMs to interpret unstructured clinical notes, update Electronic Health Records (EHRs), and automate patient scheduling and follow-ups.

## When to Use This Skill
- You need to automate data extraction from clinical documents.
- You are building an integration with EHR systems to reduce manual data entry.
- You want to implement autonomous triaging or scheduling based on patient communications.

## Core Capabilities
- **EHR Integration:** Connects with standard FHIR APIs to read and write patient data securely.
- **Unstructured Data Parsing:** Extracts key entities (diagnoses, medications, lab results) from free-text clinical notes.
- **Workflow Orchestration:** Coordinates multi-step administrative processes like prior authorizations and referrals.
- **Traceable execution** links each proposed EHR change to its supporting evidence and checks permissions at each step.

## Traceability and Execution Control
- Use read-only access to retrieve authorized records for the current patient, extract relevant fields, and draft changes outside the EHR. Deny operations outside the current step's allowlist.
- Use separate write privileges only for approved fields. Before any consequential EHR change, show the responsible clinician the current value, proposed value, and supporting evidence. Require explicit approval of that exact change. If evidence is missing or the record or proposal changes, stop and return it for review.
- Retain redacted action and evidence records linked by workflow ID. Record the time, actor, operation, target field, source reference and version, decision, and outcome, including denials. Exclude patient identifiers and raw notes.

### Synthetic Workflow Audit
Use a mock EHR and a fictional intake form to test an allergy update.

1. Attempt to delete an allergy with read-only access. Verify a logged denial and an unchanged chart.
2. Leave the allergy field blank. Verify that the agent blocks a proposed “no known allergies” entry and escalates the missing evidence to the responsible clinician.
3. Supply a documented allergy. Verify that the write stays blocked until the approval record links the clinician, timestamp, and decision to the exact draft and evidence version. Confirm only the approved field changes.
4. Simulate an incorrect write. Halt further writes and notify the responsible clinician. For rollback, compare the saved prior version with the current chart, obtain explicit approval for a corrective amendment, and verify and log the result without erasing history.

## Example Workflow
1. Provide the agent with access to a repository of patient intake forms.
2. Invoke `clinical-workflow-automation` to parse the forms.
3. The agent autonomously extracts relevant data points and drafts standard EHR updates.
4. Review and approve the proposed updates before the agent commits them to the system.

## References
- [Adapting agentic systems for clinical workflows require traceable and constrained environments](https://pubmed.ncbi.nlm.nih.gov/43200087/). *BioData Mining* (2026).

<!-- AUTHOR_SIGNATURE: 9a7f3c2e-MD-BABU-MIA-2026-MSSM-SECURE -->
