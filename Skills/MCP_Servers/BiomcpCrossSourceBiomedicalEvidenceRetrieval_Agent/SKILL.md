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
name: 'biomcp-cross-source-biomedical-evidence-retrieval'
description: 'Use the BioMCP CLI or MCP server to retrieve and reconcile PubMed, ClinicalTrials.gov, ClinVar, and openFDA records in a dated evidence table with source links, conflicts, and limitations.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Cross-Source Biomedical Evidence Retrieval with BioMCP

## Overview

Use BioMCP to follow public identifiers across publications, trial registrations, variant assertions, and drug safety reports. Preserve each source's wording, dates, and scope so readers can check which records support a finding and where the evidence remains incomplete.

## When to Use This Skill

- Trace a trial registration to its publications and compare planned outcomes with reported results.
- Check whether ClinVar submissions concern the same allele, condition, and classification type.
- Compare reports about a drug in openFDA with relevant trials or publications.
- Reproduce an earlier search or investigate missing, changed, or contradictory records.

## Core Capabilities

1. **Define the search.** Identify the question, relevant sources, date window, and any result limit. Keep public record IDs and original search terms. Exclude patient identifiers, private notes, and credentials from queries and logs.

2. **Verify access and discover tools.** Use the available interface and confirm one in-scope record or search response before expanding the query.
   - **CLI** — Run `biomcp version`, `biomcp --help`, and `biomcp source list`. Check the selected operation with help such as `biomcp get variant --help`. Request `--format json` for structured results.
   - **MCP** — Inspect the connected server's `tools/list`. In compact mode, call `search_tools` with `{"query":"trial by NCT ID"}`, then with `{"name":"trial"}` to inspect its schema. If supported, use `call_tool` with `{"name":"trial","arguments":{"action":"get","get":{"id":"NCT04631731"}}}`. Substitute the requested ID. For other modes, follow the advertised schema.
   - If neither interface works, report the failed check and link to the repository's setup instructions. Mark retrieval as blocked.

3. **Retrieve by identifier.** Use the matching command below or its discovered MCP equivalent. Replace the example variables with validated public IDs. If only a name is available, search first, inspect candidate records, and retain ambiguity until the identity is clear.

   | Source | CLI lookup | Fields to check |
   | --- | --- | --- |
   | PubMed | `biomcp get article "$PMID"` | PMID, DOI, publication date, study population, abstract or full text |
   | ClinicalTrials.gov | `biomcp get trial "$NCT_ID"` | NCT ID, arms, prespecified outcomes, study status, results availability |
   | ClinVar | `biomcp get variant "clinvar:$VARIATION_ID" clinvar` | Numeric Variation ID, accession and version, allele, condition, classification, review status |
   | openFDA FAERS | `biomcp get adverse-event "$REPORT_ID" --source faers` | Report ID and version, receipt date, drug role, reported reactions |

   For example, search `biomcp search article "$NCT_ID" --source pubmed` for papers mentioning a trial. Open each candidate PMID and verify whether it reports that trial's outcomes or merely cites the registration. Request additional record sections when the initial response lacks the relevant fields.

4. **Follow pagination.** Inspect `page`, `result.items`, and `next` for each search and requested section. Select only the continuation for that result set. Preserve filters, sort order, and any returned cursor or snapshot. Stop at exhaustion, the requested limit, or a repeated page. Record the stopping reason and any remaining continuation. Flag incomplete coverage if totals exceed the records reached without an available next page.

5. **Account for gaps.** Inspect `status`, `sources`, `incomplete`, and `absent` even on a complete batch. Distinguish a successful zero-hit search from a missing ID, an omitted field, and a failed or stale source. Check identifier spelling and documented aliases before widening a search. Respect retry delays and retry transient errors once within the time budget. Preserve successful rows and disclose unresolved gaps.

6. **Reconcile records.** Deduplicate by source, native ID, and version while retaining distinct submissions and follow-up reports. Link records using explicit cross-references. Group multiple papers from one trial under its NCT ID. For conflicting assertions, compare allele, assembly, transcript, condition, classification type, and evaluation date. For trial discrepancies, compare population, endpoint, and time point. Cite both IDs and values and mark any unresolved disagreement.

## Inputs / Outputs

**Inputs** include a research question and at least one public identifier or search term. Optional constraints include the condition, genome build, transcript, drug formulation, date range, sources, and per-source limit.

**Retrieved records** belong in a table with one row per distinct record or assertion. Use a direct source link from the response or verify a canonical link against the same ID. Mark unavailable fields explicitly. If no records were retrieved, return the column headings and explain the outcome in the search log.

| Source | Native ID and version | Record link | Retrieved (UTC, YYYY-MM-DD) | Source date and type | Reported finding and context | Evidence limitations |
| --- | --- | --- | --- | --- | --- | --- |
| {database} | {accession or ID} | [Record]({source_url}) | {access date} | {published, updated, or evaluated} | {source statement and section} | {specific gap or caveat} |

**Search log** records the interface and version if available, queries and filters, source status, pages read, counts returned and retained, stopping reasons, and any cache dates. Account for every requested ID and source, including unsuccessful lookups.

**Reconciliation** lists verified links, possible matches, and conflicting values by record ID. Keep inferred relationships out of the retrieved findings.

**Clinical interpretation** belongs in a separate section only if requested. Cite the supporting rows and state uncertainty. A trial registration alone cannot establish benefit, and spontaneous adverse event reports cannot establish causality or incidence. Avoid patient-specific treatment recommendations.

## References

- [BioMCP repository and installation instructions](https://github.com/genomoncology/biomcp)
- [BioMCP CLI command reference](https://github.com/genomoncology/biomcp/blob/main/docs/reference/commands.md)
- [BioMCP MCP tool discovery and schemas](https://github.com/genomoncology/biomcp/blob/main/docs/reference/mcp-tools.md)
- [BioMCP guidance on partial replies, source coverage, and privacy](https://github.com/genomoncology/biomcp/blob/main/docs/cautions.md)
