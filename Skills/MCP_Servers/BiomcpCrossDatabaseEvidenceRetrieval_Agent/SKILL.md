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
name: 'biomcp-cross-database-evidence-retrieval'
description: 'Use BioMCP via CLI or MCP to link PubMed articles, ClinicalTrials.gov trials, ClinVar variants and openFDA labels in reproducible evidence tables that flag conflicts and gaps.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# BioMCP Cross-Database Biomedical Evidence Retrieval

## Overview

Use BioMCP to trace a biomedical question across publications, trial registrations, variant assertions and regulatory records. Preserve the source and scope of each claim so readers can distinguish explicit cross-references from possible matches and retrieved evidence from clinical interpretation.

## When to Use This Skill

- Trace a publication to its registered study or find papers reporting a trial's results.
- Check which variant records correspond to a biomarker named in a paper or trial.
- Compare a studied intervention with the wording of a specific product label.
- Reproduce an earlier search or investigate conflicting assertions, missing records or changes since a previous retrieval.

## Core Capabilities

1. **Identify the installed interface.** Record the BioMCP version, transport and available sources. Use only public identifiers and search terms. Local clients can forward queries to external databases.

   - **CLI** — Check `biomcp --help` and `biomcp version`. If the version command differs, use the form shown by help. For an authorized new installation, the repository documents `uv tool install biomcp-cli`. Check each subcommand's `--help` before using the 1.0 examples below. Request `--format json` if configuration overrides the default.
   - **MCP** — Use a configured connection or inspect `biomcp mcp-config` for local setup. Record the server version from initialization when available. Inspect `tools/list` and each required input schema. Refresh discovery after upgrades. If the client exposes typed tools directly, send the action object to the matching tool. For a single `biomcp` tool, follow its advertised argument schema.
   - **Compact MCP catalog** — With `search_tools`, submit `{"query":"search clinical trials"}`, then load the returned definition with `{"name":"trial"}` if that name is present. For a matching schema, pass this object to `call_tool` and read `structuredContent` or the JSON text fallback once.

   ```json
   {"name":"trial","arguments":{"action":"search","search":{"condition":"melanoma"}}}
   ```

2. **Normalize identifiers before joining records.** Keep the original input beside each resolved identifier and record the evidence for the mapping.

   - Keep PMID, PMCID and DOI in separate fields. Strip DOI resolver prefixes for comparison. Uppercase registry IDs and check that an NCT identifier has eight digits after `NCT`.
   - Resolve gene aliases to a species and approved symbol. For DNA variants retain transcript accession and version with HGVS, or assembly, position, reference and alternate alleles. Treat a protein change or rsID as a search key until the allele is resolved.
   - Preserve ClinVar Variation ID and versioned accessions. Distinguish variant aggregates (VCV), condition records (RCV) and submissions (SCV). Keep alternative mappings visible when identity remains uncertain.
   - Resolve a drug name to the intended ingredient, formulation and product. Keep the label set ID and version when available. A shared ingredient alone cannot identify the label.

3. **Search each source, then fetch exact records.** Use source-specific filters and record the actual query. Treat search hits as candidates. The following public examples use the same melanoma study so the direction and strength of each link can be checked.

   **Find publications and trials by topic.** Compare the disease, intervention and biomarker in each hit. Record any broader search as a separate query if the initial filters yield no matches.

   ```sh
   biomcp search article 'BRAF V600E' --source pubmed --disease melanoma --drug vemurafenib --limit 5
   biomcp search trial --source ctgov --condition melanoma --intervention vemurafenib --limit 5
   ```

   **Trace a paper to its trial.** The abstract of PMID 21639808 names NCT01006980. Verify that identifier and inspect the registry's reference types and eligibility text. Record the direction of each explicit link. A background citation alone does not establish that a paper reports the trial's results.

   ```sh
   biomcp get article 21639808
   biomcp get trial NCT01006980 --section references --section eligibility
   ```

   **Check the variant and label independently.** Compare the study's BRAF V600E wording with ClinVar Variation ID 13961, which describes `NM_004333.6:c.1799T>A` (`p.Val600Glu`). Mark the study link as a protein-level match unless the study also establishes the DNA allele. Check the selected product before extracting its indication. Keep the label's effective date separate from the study period.

   ```sh
   biomcp search variant --gene BRAF --protein V600E
   biomcp get variant clinvar:13961 clinvar --clinvar-kind scv --limit 5
   biomcp get drug vemurafenib --source openfda-label --section label --label-section indications_and_usage
   ```

4. **Page and reconcile results.** Inspect `status`, `sources`, `result.items` and any `page`, `next`, `absent` or `incomplete` fields for each response.

   - Follow the relevant continuation in `next` after checking that it preserves the intended query. Keep opaque cursors unchanged. Track search pages, variant candidates and individual record sections separately. An eligibility offset may count characters while a references offset counts records.
   - Log page arguments, returned counts and reported totals. Stop at exhaustion or the agreed cap. Flag repeated continuations, failed pages, unexplained count gaps and capped runs as incomplete. Report the last successful page and the next available continuation.
   - Collapse duplicate hits by source, record ID, version and assertion or section. Retain every contributing query ID. Keep separate papers on the same trial and separate submissions on the same allele.

5. **Account for missing or conflicting evidence.** Classify gaps before drawing conclusions.

   - A successful empty search means no matches under those filters. For exact lookups check `absent` even when a multi-ID response is complete. Verify the namespace, spelling and version before retrying a missing ID.
   - Record unavailable sources, stale data, missing keys, unsupported filters and failures separately. For transient errors, honor any retry delay and retry once within the time budget. Retain successful rows and describe unresolved gaps.
   - Compare conflicting claims only after aligning allele, condition, assertion type, population, endpoint and time point as applicable. Separate germline pathogenicity, somatic oncogenicity and somatic clinical impact. For comparable disagreements, show both claims with submitter, review status and evaluation date when available. Leave unresolved conflicts explicit.
   - Attribute findings to their sources. Separate planned outcomes from posted results and published analyses. Keep any requested interpretation in a clearly labeled section. Retrieval alone cannot establish individual eligibility, diagnosis or treatment suitability.

## Inputs / Outputs

**Inputs** include a research question, public identifiers or search terms, relevant sources, date range, inclusion criteria and any page, record or time limit. State which date field each filter uses. If a source cannot reconstruct a historical snapshot, disclose that limitation.

**Return an evidence table** with one row per source claim. Use the following columns or equivalent named fields.

| Field | What to record |
|---|---|
| Query and provenance | Query ID, database, stable source URL, record ID and version, supporting field or section |
| Evidence | Source-reported finding, population or condition, assertion type, endpoint and units where applicable |
| Link | Related ID, relationship, supporting identifier or text, and confidence basis such as explicit reference, protein match or unresolved candidate |
| Dates | Publication, evaluation or effective date as applicable, record last update, database release or refresh date, and retrieval time in UTC |
| Limitations | Review status, conflict group, missing fields and coverage warnings |

Use `unknown` for undisclosed dates and preserve the precision supplied. Never substitute retrieval time for a database update. If no records qualify, return the table headings with a source-by-source explanation.

**Include a query log** keyed to the table. Capture the version, interface, normalized inputs, exact commands or tool arguments without secrets, filters, sort order, page history, source statuses, unique counts and stopping reason. Before delivery, check that every claim traces to a record and query, every requested source has an outcome, and every inferred link is labeled.

## References

- [BioMCP repository and setup](https://github.com/genomoncology/biomcp)
- [BioMCP command reference](https://github.com/genomoncology/biomcp/blob/main/docs/reference/commands.md) and [MCP tool schemas and modes](https://github.com/genomoncology/biomcp/blob/main/docs/reference/mcp-tools.md)
- [BioMCP version migration](https://github.com/genomoncology/biomcp/blob/main/docs/upgrade.md) and [source limitations and partial replies](https://github.com/genomoncology/biomcp/blob/main/docs/cautions.md)
- [BRIM-3 publication, PMID 21639808](https://pubmed.ncbi.nlm.nih.gov/21639808/) and [ClinicalTrials.gov study NCT01006980](https://clinicaltrials.gov/study/NCT01006980)
- [ClinVar Variation ID 13961, BRAF p.Val600Glu](https://www.ncbi.nlm.nih.gov/clinvar/variation/13961/)
