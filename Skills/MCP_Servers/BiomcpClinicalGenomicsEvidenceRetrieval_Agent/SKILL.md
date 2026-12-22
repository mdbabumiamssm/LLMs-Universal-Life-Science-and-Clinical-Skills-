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
name: 'biomcp-clinical-genomics-evidence-retrieval'
description: 'Use the BioMCP CLI or MCP server to retrieve and reconcile PubMed articles, ClinicalTrials.gov studies, ClinVar assertions and openFDA records in a dated evidence table with links to each source.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# BioMCP Clinical and Genomic Evidence Retrieval

## Overview

Use BioMCP to trace a biomedical research question from a gene, variant, condition or drug to the records that support each finding. Keep study outcomes, registry entries, variant classifications and regulatory statements distinct so readers can check the evidence and understand apparent disagreements.

## When to Use This Skill

- Check which BioMCP commands or MCP tools can answer a research question.
- Link a publication to a registered trial and compare the reported and planned endpoints.
- Investigate whether ClinVar submissions disagree about the same allele and condition.
- Compare a drug study with US labeling, approval history or adverse event reports.
- Refresh an evidence table while retaining record identifiers, versions and retrieval dates.

## Core Capabilities

1. **Verify the available interface.** Use the configured route and record its version when exposed.
   - For the CLI, check `command -v biomcp`, `biomcp version` and `biomcp --help`. Check the relevant subcommand with `--help` before using version-dependent flags.
   - For MCP, inspect the connected server's tool list. If it exposes `search_tools` and `call_tool`, discover a tool with `search_tools` using `{"query":"clinical trials"}`, then request its schema with `{"name":"trial"}` if that name was returned. Pass the selected name and schema-valid arguments to `call_tool`. For directly exposed tools, follow their advertised schemas.
   - Confirm access with a read-only lookup such as `biomcp get gene KRAS` or its MCP equivalent. Check the returned entity and source status. If one route fails, try the other configured route. If neither works, report the failed check and the setup reference. Never present an unexecuted query as a result.

2. **Define the question and resolve identities.** Use public search terms only. Exclude patient identifiers and private clinical text. Record the original terms, synonyms, population, endpoint and date cutoff. For a variant, retain the gene, HGVS expression, transcript version, genome assembly and alleles when available. If a protein change maps to multiple alleles, keep the candidates separate until a source or additional input resolves the match.

3. **Route each claim to its source.** Use only the rows relevant to the question. The examples show CLI searches. For MCP, map the same entity, action and filters to the discovered schema.

   | Question | BioMCP starting point | Evidence to retain |
   | --- | --- | --- |
   | What did a study report? | `biomcp search article 'AKT1 E17K'` | PubMed PMID, DOI or PMCID when available, study design, cohort, endpoint and result. Mark abstract-only findings. |
   | What was registered? | `biomcp search trial --condition melanoma` | ClinicalTrials.gov NCT ID, phase, recruitment status, planned outcomes, posted results and last update. |
   | How was an allele classified? | `biomcp search variant 'BRAF V600E'`, then `biomcp variant assertions --source clinvar --kind scv "$variant_id"` after setting `variant_id` to the resolved ID | ClinVar Variation ID, versioned VCV, RCV or SCV accessions as available, condition, classification type, submitter, review status and evaluation date. |
   | What does the US label say? | `biomcp search drug --source openfda-label imatinib` | openFDA label set ID, version, effective date, formulation and relevant section. |
   | Which approval action is documented? | `biomcp search drug --source drugsfda imatinib` | Drugs@FDA application number, product, submission type and number, decision and date. |
   | Which events were reported? | `biomcp search adverse-event --source faers --drug imatinib` | FAERS report ID, version, suspected drug and event term. Spontaneous reports alone cannot establish causality or incidence. |

4. **Verify each record and coverage.** Open selected hits by ID using the corresponding `get` command or MCP action. Check the original source page when a key field is missing or disputed. Capture the record URL and the section, table or field supporting the claim. Inspect `status`, `sources`, `incomplete` and `absent` when present. Follow relevant pagination in `next` until the scope is covered or the requested limit is reached. Report truncation, stale data and failed sources separately from a completed search with zero matches.

5. **Reconcile discrepancies.** Deduplicate repeated hits by source, identifier and version. Link a paper to a trial through an explicit NCT ID or verified registry citation. Keep multiple reports of one cohort linked to avoid counting participants twice. Compare population, endpoint, follow-up and record dates before calling two results contradictory. For ClinVar, compare submissions for the same allele, condition and classification type. Keep germline pathogenicity separate from somatic clinical impact. Preserve both assertions and their dates when disagreement remains. Explain any resolution with the supporting records.

6. **Check the synthesis.** Match every conclusion to a table row. Distinguish planned outcomes from measured results and verify indication wording against the applicable label. Flag missing evidence and unresolved conflicts. Keep conclusions at the research level and avoid individual treatment or eligibility decisions.

## Inputs / Outputs

**Inputs** include a research question and at least one search term or record identifier. Optional constraints include disease context, variant coordinates, population, intervention, comparator, endpoint, study status, jurisdiction, date range and result limit.

**Outputs** include a concise answer, an evidence table and a search log. Use one row per source assertion or finding. Link the native identifier to the verified record. Label each source date by meaning and record the actual retrieval date separately. For cached records, include the upstream retrieval date when supplied.

| Claim and context | Source and linked ID | Version and source date | Retrieved (UTC) | Evidence and location | Limitations or conflict |
| --- | --- | --- | --- | --- | --- |
| Question or endpoint | Database and accession | Version and dated event | YYYY-MM-DD | Finding and supporting field | Gap or competing record ID |

In the log, record the interface, version if known, exact public queries, filters, search dates, pages reviewed and source outcomes. If no records qualify, return the table headers and explain the outcome for each searched source. Use “not reported” for missing fields and never infer identifiers or dates.

## References

- [BioMCP repository and installation instructions](https://github.com/genomoncology/biomcp)
- [BioMCP CLI command reference](https://github.com/genomoncology/biomcp/blob/main/docs/reference/commands.md)
- [BioMCP tool discovery and MCP call examples](https://github.com/genomoncology/biomcp/blob/main/docs/reference/mcp-tools.md)
- [BioMCP guidance on privacy, partial replies and source freshness](https://github.com/genomoncology/biomcp/blob/main/docs/cautions.md)
