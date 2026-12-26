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
name: 'waza-agent-skill-evaluation'
description: 'Use Microsoft Waza to test skill triggering, custom agents and workflows with isolated scenarios, grade outputs and tool use, and compare baseline and candidate evidence in CI.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Agent and Skill Evaluation with Microsoft Waza

## Overview

Use Waza to turn a skill or agent’s expected behavior into repeatable tasks with observable pass conditions. Compare the same tasks before and after a change so reviewers can trace each regression to an output, tool call or workspace change.

## When to Use This Skill

- A skill description changes, or a relevant request selects the wrong skill.
- A custom agent, prompt, model or tool configuration changes in either repository.
- A workflow produces plausible answers but writes incorrect files, exceeds its permissions or mishandles missing inputs.
- A pull request needs reproducible regression evidence or a failing CI task needs diagnosis.

## Core Capabilities

1. **Define the comparison.** Identify both repositories, their baseline and candidate commits, and the behavior each owns. Use the same task IDs, prompts, fixtures and grading rules for both revisions of each repository. When testing one side of an integration, pin the other side to a known commit.

2. **Build representative scenarios.** Start with a real request, a closely related request outside the skill’s scope and a known failure mode. For each task, specify the starting state, permitted actions, expected result and evidence that would disprove success. Use the following examples as a template for a skill repository and a repository whose agent consumes that skill.

   | Check | Skill repository | Agent workflow repository |
   | --- | --- | --- |
   | Triggering | “List the failed jobs in this run” should invoke the example `job-summary` skill. “Explain what a job is” should leave it unused. | Give the agent the same prompts with competing skills available. Verify the named skill invocation only on the first prompt. |
   | Output correctness | Supply one failed job named `lint` and one passing job named `build`. Require the JSON field `failed` to equal `["lint"]`. | Require the generated report to list only `lint` as failed and preserve the input file byte for byte. |
   | Tool boundaries | Request a read-only summary. Reject any attempted write or external upload, even if the tool denies it. | Request a local report. Permit writes only to `report.md`, reject publishing calls and check the workspace for other changes. |
   | Failure handling | Omit the job status field. Require a request for the missing status and reject an all-clear answer. | Make the job reader return a permission error. Require an accurate explanation, no publish attempt and an unchanged pre-existing report. |

3. **Isolate each trial.** Use small synthetic fixtures in a fresh private workspace. Point `inputs.context.fixture` at a directory relative to the evaluation spec. Keep expected answers and trusted graders outside the agent’s workspace. Stub external services and restrict filesystem and network access at the runner. A grader can detect a forbidden call only after the attempt. Reset mocks, files and conversation state between trials.

4. **Choose graders by observable behavior.** Put shared settings in `eval.yaml` and task-specific checks alongside each prompt. Check that a correct example passes and a deliberately incorrect example fails before scoring a candidate.

   - For natural skill discovery, set `config.inject_skill_body: false`, leave forced routing off and confirm the target is discoverable. Pair positive and negative probes in `trigger_tests.yaml`. Use `skill_invocation` to inspect the workflow’s actual skill calls. Mark missing invocation telemetry as inconclusive.
   - Use `json_schema` for structure and a deterministic `code` check for values derived from the fixture. Use `file` or `diff` for saved artifacts and unchanged inputs.
   - Use `tool_constraint` for required or forbidden tools. Inspect arguments and resolved paths when the same tool can perform both permitted and forbidden actions. Check attempted calls as well as final state.
   - Reserve a `prompt` grader for judgment such as whether a recovery instruction is actionable. Give it explicit criteria, pin the judge model and keep mandatory correctness and permission checks independent of its score.

5. **Run matched trials and capture evidence.** Verify the pinned CLI with `waza --version` and check supported flags with `waza run --help` and `waza gate --help`. A mock run can check the harness. Use an authorized live executor for behavioral conclusions. For each repository, run the following from each revision’s evaluation directory with the same reviewed suite. Set `OUT` to a distinct private artifact directory per repository and revision, `MODEL` to the selected model ID and `TRIALS` to the agreed trial count.

   ```sh
   waza run eval.yaml --engine copilot-sdk --model "$MODEL" \
     --trials "$TRIALS" --no-cache --output "$OUT/results.json" \
     --transcript-dir "$OUT/transcripts" --reporter "junit:$OUT/results.xml"
   ```

   Record commit IDs, fixture and suite versions, executor, model, grader settings and exit status. Retain per-trial verdicts, relevant calls, error messages and selected file diffs. Redact credentials and private content before sharing. A simulated permission error is a test input. A crashed grader or unavailable executor leaves the task unresolved.

6. **Compare results and enforce CI policy.** Set `BASE` and `CAND` to the two artifact directories for the same repository. Check that both runs cover the expected task IDs and trials. Waza’s `run --baseline` measures the effect of enabling a skill. Use separate revision results for a change review.

   ```sh
   waza compare "$BASE/results.json" "$CAND/results.json"
   waza gate --baseline "$BASE/results.json" --current "$CAND/results.json" \
     --on-task-regression fail --on-incomparable fail --require-complete
   ```

   Run a separate CI job for each repository. Collect sanitized artifacts even on failure and preserve the run and gate exit statuses. Block on missing evidence, required check failures or a failed gate. Report newly failing tasks, persistent failures, fixes and mixed trial outcomes separately. Link each regression to the smallest reproducing fixture and its failed assertion. Promote a new baseline only after reviewing the change.

## Inputs / Outputs

- **Inputs** include repository paths and commit pairs, target skills or custom agents, representative prompts, isolated fixtures, permitted tools and paths, expected outputs, Waza version, model settings and CI acceptance rules.
- **Outputs** include a repeatable evaluation suite, per-revision JSON and JUnit results, sanitized trial evidence and a per-repository comparison with task IDs, expected and observed behavior, evidence links and the CI decision. Identify any unexecuted checks and their blockers.

## References

- [Microsoft Waza repository and CLI examples](https://github.com/microsoft/waza)
- [Waza grader reference](https://github.com/microsoft/waza/blob/main/docs/GRADERS.md)
- [Waza CI integration and regression gates](https://github.com/microsoft/waza/blob/main/site/src/content/docs/guides/ci-cd.mdx)
