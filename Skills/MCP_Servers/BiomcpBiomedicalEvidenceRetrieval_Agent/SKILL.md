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
name: 'biomcp-biomedical-evidence-retrieval'
description: 'Use the BioMCP CLI or MCP server to search PubMed, ClinicalTrials.gov, ClinVar and openFDA, reconcile record identifiers and report deduplicated evidence with source links and limitations.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Biomedical Evidence Retrieval with BioMCP

## Overview

Use BioMCP to retrieve publications, trial registrations, variant assertions and regulatory records for a biomedical research question. Keep each finding tied to its original record so readers can verify the claim, see when the source changed and repeat the search.

## When to Use This Skill

- Find papers and registered trials for a condition, intervention or variant.
- Resolve an ambiguous variant and compare ClinVar classifications or submissions.
- Check the wording of a product label or investigate reported adverse events.
- Reproduce an earlier search, reconcile overlapping results or trace a claim to its source.

## Core Capabilities

1. **Verify the interface.** For a local installation, run `biomcp version` and `biomcp source list`. If the CLI is missing and installation is authorized, use `uv tool install biomcp-cli` and repeat the checks. Inspect the relevant command's help, such as `biomcp search variant --help`. Test each requested source with a small query and confirm its state in `sources`.

2. **Discover MCP tools.** For local clients, use `biomcp mcp-config` to obtain the configuration for `biomcp serve`. The hosted endpoint is `https://biomcp.org/mcp`. Inspect the connected server's tool list. In compact mode, call `search_tools` with `{"query":"clinical trials"}`, then with `{"name":"trial"}` to load the schema. Pass the following example to `call_tool`. If the client exposes `trial` directly, send only the inner `arguments` object to that tool.

   ```json
   {"name":"trial","arguments":{"action":"search","search":{"condition":"melanoma","limit":5}}}
   ```

3. **Resolve identifiers.** Preserve the original terms and record each verified mapping. Strip display prefixes from PMIDs, uppercase NCT IDs and keep leading zeros. Link a DOI or PMCID to a PMID only when the article record confirms the match. For variants, check the assembly, reference and alternate alleles, and transcript version where applicable. An rsID may resolve to several alleles. Keep unresolved candidates separate.

4. **Search by evidence type.** Adapt these independent CLI examples to the question. For MCP, load the corresponding entity schema and supply the equivalent filters. Record any source-specific changes to the requested filters.

   | Source | Example query | What to verify before citing |
   | --- | --- | --- |
   | PubMed | `biomcp search article --source pubmed --gene BRAF --variant V600E --since 2024 --limit 5` | Open the PMID with `biomcp get article`. Capture study design, population and outcome. Mark findings based only on an abstract. |
   | ClinicalTrials.gov | `biomcp search trial --condition melanoma --variant "BRAF V600E" --status RECRUITING --limit 5` | Open the NCT ID with `biomcp get trial`. Check eligibility text, phase, last update and whether results are posted. A variant may appear in exclusion criteria. |
   | ClinVar | `biomcp search variant --source clinvar --gene BRAF --coding 'c.1799T>A' --limit 5` | Confirm the transcript and allele. For a verified Variation ID such as `clinvar:13961`, use `biomcp variant assertions clinvar:13961 --source clinvar --kind scv` to inspect submissions. |
   | openFDA labels | `biomcp search drug vemurafenib --source openfda-label --limit 5` | Open the matching label set and read the relevant section. Check product, version, effective date and any warning about currency. Verify approval history separately in Drugs@FDA when requested. |
   | openFDA adverse events | `biomcp search adverse-event --source faers --drug vemurafenib --reaction rash --limit 5` | Open individual report IDs with `biomcp get adverse-event`. Check drug role and reaction. Spontaneous reports may be duplicated and cannot establish causality or incidence. |

5. **Check coverage.** Inspect JSON `status`, each entry in `sources` and any section warnings. Compare `page.returned` with `page.total` when available. Follow the pagination entry in `next` with the original filters until the requested limit or the final page. Record where retrieval stopped. Report a successful empty search as zero matches for those parameters. Flag unavailable sources, partial results and rejected filters separately.

6. **Deduplicate at the record level.** Merge repeated hits by source and primary ID, retaining every matching query. Use PMID for publications, NCT ID for trials, label set ID plus version for labels and report ID plus version for FAERS. Group revisions under the same record. Link publications to a trial only when the source confirms the relationship. Count the trial once even if several papers describe it.

7. **Preserve disagreements.** In ClinVar, distinguish the variant aggregate (VCV), condition record (RCV) and submission (SCV). Preserve accession and version, condition, classification domain, submitter, review status and evaluation date where available. Compare assertions within the same domain and condition. Report conflicting interpretations without collapsing germline pathogenicity, somatic clinical impact and oncogenicity into one verdict.

8. **Report traceable findings.** Group claims by evidence type and link each to the primary record. Verify that each link resolves to the cited identifier and supports the claim. If a direct link is unavailable, give the source, identifier and exact lookup command and flag the gap. Distinguish registered endpoints from observed outcomes and label wording from research findings.

## Inputs / Outputs

**Inputs**

- A research question, public identifiers or search terms, and the sources to consult. Exclude patient identifiers and credentials from queries and reports.
- Optional date range, population, variant reference sequence, trial status, product, inclusion criteria and result limit.

**Outputs**

- A query log with a query ID, UTC retrieval date, interface and available version, exact command or MCP arguments, source, filters, sort order, pages, counts and retrieval status.
- A deduplicated evidence table with one row per retained record or assertion, its query IDs, evidence type, primary ID and version, source link, record date, retrieval date, supported finding and limitations.
- A concise synthesis that identifies disagreements, unresolved identities and gaps in coverage. Account for every requested source, including those that returned no usable records.

## References

- [BioMCP repository and installation instructions](https://github.com/genomoncology/biomcp)
- [BioMCP CLI commands and source-specific filters](https://github.com/genomoncology/biomcp/blob/main/docs/reference/commands.md)
- [BioMCP tool discovery, schemas and MCP calls](https://github.com/genomoncology/biomcp/blob/main/docs/reference/mcp-tools.md)
