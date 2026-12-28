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
name: 'drug-repurposing-mechanism-audit'
description: 'Audit a proposed drug-repurposing mechanism by tracing directed biomedical knowledge graph paths, checking edge provenance and conflicting literature, and separating mechanistic hypotheses from clinical evidence.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Knowledge Graph Auditing for Drug Repurposing Mechanisms

## Overview

This skill checks whether each claim in a proposed drug-repurposing explanation follows from the relationships recorded in a biomedical knowledge graph. It traces those relationships to their sources and checks independent studies for support or disagreement. The audit reports graph fidelity, mechanistic plausibility, and evidence of clinical benefit separately.

## When to Use This Skill

- A repurposing model proposes a drug for a new indication and supplies a mechanistic rationale.
- A generated explanation links a drug, target, pathway, and disease through several graph edges.
- A reviewer needs to resolve conflicting findings, ambiguous identifiers, or claims that infer causation from association.
- A research team needs to identify which parts of a hypothesis have independent support before prioritizing further review.

## Core Capabilities

1. **Break the explanation into testable claims.** Assign each claim an ID and retain its original wording. Specify the subject, predicate, object, expected effect, and relevant biological context. Separate target engagement, downstream effects, and patient outcomes.
2. **Normalize entities.** Map each label to a typed identifier, such as ChEMBL for compounds, UniProt for proteins, Reactome for pathways, or MONDO for diseases. Retain aliases and mapping sources. Distinguish salts, active metabolites, genes, protein isoforms, species, and disease subtypes. Flag ambiguous matches and pause only the paths that depend on them.
3. **Reconstruct directed paths.** Trace each claim through ordered graph edges. Check the stored predicate and its inverse against the graph schema before traversing an edge backward. Record activation, inhibition, or unknown effect separately from edge direction. Carry an effect through a path only when each step has a compatible context and a known causal sign.
4. **Trace each edge to its source.** Capture the graph release, edge ID or exact triple, source database and accession, evidence type, and supporting publication or record. Distinguish curated observations from text-mined or predicted links. Group records derived from the same study so duplicate imports count once.
5. **Verify the evidence independently.** Read the cited primary result, then search PubMed with normalized names, aliases, and terms for both the proposed and opposing effects. Look for studies beyond the graph citations and check for reused cohorts or datasets. Log the query, date, PMID or DOI, result location, and whether only the abstract was accessible.
6. **Reconcile conflicting findings.** Compare species, tissue, disease stage, exposure, timing, and endpoints before calling two findings contradictory. Keep null results distinct from opposite effects. Preserve both findings and explain whether context resolves the disagreement or leaves the claim contested.
7. **Limit conclusions to the evidence.** Flag every change in meaning between the graph and the explanation. For example, `drug binds protein` and `protein associated with disease` leave both inhibition and therapeutic benefit unproven. Even when individual edges hold, label the combined mechanism as a hypothesis unless a study directly tests the chain.

## Inputs / Outputs

### Inputs

- **Required** — A drug, proposed indication, and explanation or candidate evidence path to audit.
- **Graph evidence** — A graph release or accessible source, its relation definitions, and any supplied triples, paths, or source records. If the graph is inaccessible, mark graph fidelity as unverified and continue the literature review.
- **Optional scope** — Species, tissue, patient population, endpoint, evidence cutoff, candidate publications, and priority claims.

### Outputs

Return a concise audit with the following records linked by claim and edge IDs.

| Record | Required contents |
| --- | --- |
| Entity map | Original label, entity type, normalized ID, mapping source, unresolved alternatives |
| Path ledger | Claim ID, ordered edge IDs, stored triples, traversal direction, effect sign, context, missing links |
| Evidence ledger | Edge ID, provenance, primary result, independent study or search gap, contrary evidence, access limits |
| Claim assessment | Original wording, graph match, evidence verdict, reason, and a revision that reflects the evidence |
| Clinical evidence | Human study design, population, comparator, endpoint, result, and citation where available |

Use `supported` for a claim directly backed in the stated context, `mixed` for unresolved conflicting evidence, `contradicted` for direct opposing evidence without comparable support, and `unsupported` when inspected evidence fails to justify the wording. Use `unverified` when access, identity, or time prevents assessment. A missing graph edge alone cannot refute a claim.

Close with the strongest defensible mechanism, its weakest necessary link, and the evidence needed to resolve it. State whether independent studies tested the full chain and whether human outcomes were assessed. If time runs short, prioritize claims essential to the conclusion and list unchecked claims explicitly.

## References

- [A knowledge graph-grounded framework for faithful mechanistic explanation in computational drug repurposing](https://pubmed.ncbi.nlm.nih.gov/43186569/)
- [Systematic integration of biomedical knowledge prioritizes drugs for repurposing](https://pubmed.ncbi.nlm.nih.gov/28936969/)
