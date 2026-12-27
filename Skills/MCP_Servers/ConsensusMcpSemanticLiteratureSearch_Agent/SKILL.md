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
name: 'consensus-mcp-semantic-literature-search'
description: 'Use Consensus MCP to find papers by research question, supplement ranked results with structured database searches, resolve article identifiers, and verify claims against primary publications.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Consensus MCP Semantic Literature Search

## Overview

Use Consensus MCP to discover papers that address a question even when researchers use different terminology across disciplines. Pair ranked results with a structured database search and trace each reported claim to the primary publication. Keep a search log so another reviewer can repeat the queries and identify gaps in coverage.

## When to Use This Skill

- A research question spans disciplines or lacks a settled set of keywords.
- A literature review needs candidate studies beyond an existing database search.
- A draft cites a finding that needs a verified article identifier and a supporting passage.
- A reviewer needs to understand which searches produced each study and what remained inaccessible.

## Core Capabilities

1. **Frame the question.** Identify the population or setting, intervention or exposure, comparator, outcome and time frame where applicable. Define eligibility criteria before screening. Phrase the question neutrally, for example, “How does shift work relate to sleep duration in nurses?” Split distinct outcomes into separate searches.

2. **Run a semantic search.** Use an available MCP client connected to `https://mcp.consensus.app/mcp`. Inspect the advertised `search` parameters and submit the natural-language question. Apply only supported filters justified by the eligibility criteria. If access fails, log the failure and continue with the structured search. Keep unexecuted queries clearly marked as planned.

3. **Inspect relevance and refine.** Compare titles and abstracts with the eligibility criteria. Mark each record as include, exclude or uncertain and give a reason. If results drift toward a different population, name the intended group more precisely. If results are sparse, try terminology from relevant papers or relax one optional filter. Log each variation separately and retain conflicting findings.

4. **Supplement with a structured search.** Choose a database appropriate to the field. In PubMed, combine synonyms with `OR` and concepts with `AND`. For the example above, try `("shift work"[tiab] OR "night shift"[tiab]) AND ("Nurses"[mh] OR nurs*[tiab]) AND "sleep duration"[tiab]`. Inspect Search Details for translation warnings. Screen additional records under the same criteria and record which studies appeared only in the database search.

5. **Resolve identifiers and duplicates.** Follow each DOI through `https://doi.org/` and compare the title, first author, journal and year with the publisher record. Search PubMed by title and author for missing biomedical identifiers. Flag conflicting matches as unresolved. Merge duplicate records by confirmed DOI or PMID, retaining every query ID and rank. Link preprints, published versions and related reports so one study is counted once.

6. **Verify each claim.** Use reviews and generated takeaways to locate primary studies. Check the original methods and results for the population, comparison, outcome, follow-up, effect estimate and uncertainty. Cite the relevant section, table or figure and check for corrections or retractions. Distinguish associations from causal findings. If only an abstract is available, label the evidence accordingly and leave details absent from the abstract unverified.

7. **Report coverage.** State why screening stopped, which ranks or pages were examined and what remains unscreened. Record access restrictions, result caps, missing metadata and database scope. Rankings and indexes can change on rerun. If no eligible studies were found, limit that conclusion to the searches and records examined.

## Inputs / Outputs

**Inputs**

- A research question or claim and any eligibility criteria, date limits or language restrictions.
- Optional seed papers, identifiers, prior searches, available MCP access and preferred databases.

**Outputs**

- **Search log** with one row per query ID, including timestamp with time zone, source, exact query, filters, sort order, retrieval limit, returned and screened counts, and access issues. Mark unavailable counts as unknown.
- **Evidence table** linking each study to query IDs, source ranks, citation, verified DOI or PMID when available, screening decision and reason, study design, result, access level and supporting passage location.
- **Synthesis** linking each claim to its primary source and labeling it supported, contradicted or unresolved. Explain material disagreements and coverage gaps. Distinguish a failed search from a completed search with zero matches.

## References

- [Official Consensus MCP server, search tools and access limits](https://github.com/Consensus-NLP/consensus-mcp)
- [PubMed User Guide for search fields, Boolean operators and citation lookup](https://pubmed.ncbi.nlm.nih.gov/help/)
