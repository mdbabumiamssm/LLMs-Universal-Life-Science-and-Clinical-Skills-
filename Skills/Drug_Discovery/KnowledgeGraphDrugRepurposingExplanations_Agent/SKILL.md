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
name: 'knowledge-graph-drug-repurposing-explanations'
description: 'Audit a proposed drug repurposing mechanism by tracing drug–target–disease paths in a knowledge graph, checking each link against publications, and separating computational hypotheses from experimental evidence.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Knowledge Graph-Grounded Drug Repurposing Explanations

## Overview

Trace a proposed drug repurposing mechanism from the drug through its molecular targets to a disease-relevant outcome. Check whether the explanation faithfully represents the graph and whether published experiments support each step. A graph can accurately encode an association while leaving its causal direction unresolved.

## When to Use This Skill

- A repurposing model ranks a drug for a new indication and a reviewer needs a traceable biological rationale.
- A generated explanation names targets, pathways, or effects that may be absent from the retrieved graph.
- Databases disagree about compound identity, target action, or the direction of a disease effect.
- A research team needs to know which parts of a proposed mechanism have experimental support.

## Core Capabilities

1. **Define the claim.** Record the drug, disease subtype, proposed target action, and measurable outcome. State which change in the outcome would indicate benefit. Preserve the original prediction and split any supplied explanation into individually testable claims.

2. **Reconcile identifiers.** Map each source label and identifier to a stable, typed identifier, such as ChEMBL for compounds, UniProt for proteins, and MONDO for diseases. Record the mapping source and species. Keep salts, active metabolites, genes, protein isoforms, and disease subtypes distinct unless a documented mapping justifies merging them. Flag ambiguous matches and exclude them from definitive paths.

3. **Reconstruct the paths.** Start with the paths supplied by the model. If unavailable, retrieve paths from the specified graph and label them as independently reconstructed. Record the graph release or access date, query constraints, and source record for each edge. Assign path and edge IDs. Preserve alternative routes with different targets or opposing effects. Exclude the candidate prediction itself as evidence for its own mechanism.

4. **Check direction and effect.** Read each predicate in its stored subject-to-object direction. Document any inverse predicate used for traversal. Mark the effect on the stated endpoint as increasing, decreasing, or unknown. Combine signs only across compatible causal steps in the same biological context. Binding alone leaves activation or inhibition unknown, and pathway membership alone leaves downstream effects unknown.

5. **Verify each publication.** Follow the edge citation to the primary study. Check the PMID or DOI, measured entities, intervention, comparator, endpoint, effect direction, and biological model. Record a figure, table, or passage locator and mark abstract-only checks. Distinguish direct measurements from author interpretations. Count multiple database records derived from one experiment as a single line of evidence.

6. **Investigate conflicts.** Search the mapped names and synonyms alongside the endpoint, opposite effects, and null findings. Compare species, tissue, disease stage, exposure, and timing before calling results contradictory. Record comparable opposing findings side by side. Distinguish a null result from an opposite effect and an inaccessible source from negative evidence.

7. **Audit the narrative.** Link each mechanistic clause to its edge IDs and supporting studies. Identify omitted qualifiers, reversed relations, and claims missing from the graph. Keep literature-only findings separate from the original path. If the model's reasoning trace is unavailable, state that the reconstructed path cannot establish why the model made its prediction.

8. **Classify the mechanism.** Use the following evidence levels and flag unresolved contradictions separately. Identify the weakest necessary link and explain how it limits the conclusion.
   - **Computational hypothesis** — no proposed mechanistic step has direct experimental support in the evidence reviewed.
   - **Partially supported mechanism** — experiments support individual steps, but the connection between drug action and the disease outcome remains inferred.
   - **Experimentally supported mechanism in the stated model** — experiments link the drug to the outcome and demonstrate that the proposed target or pathway mediates that effect. Specify the model and endpoint. Clinical benefit requires separate clinical evidence.

## Inputs / Outputs

### Inputs

- **Required** — a candidate drug and disease, plus a graph extract, accessible graph source, or retrieved paths with provenance.
- **Optional** — proposed explanation, prediction score, model trace, target or pathway constraints, species, tissue, endpoint, publications, and evidence cutoff date.

If graph evidence is unavailable, identify the missing records and mark graph fidelity as unassessable. Preserve any verifiable literature findings without inventing graph edges.

### Outputs

Return a research report with the following elements.

- **Scope and identifier map** — query, graph version, search date and limits, original IDs, normalized IDs, mapping sources, and unresolved ambiguities.
- **Path inventory** — one ordered sequence per path, such as `P1: drug —[E1 inhibits]→ target —[E2 associated with]→ disease`. In this example, E2 leaves the effect on disease unknown.
- **Evidence table** — one row per edge and study, retaining rows for uncited edges.

  | Path / edge | Subject, predicate, object | Effect | Graph record | PMID or DOI and locator | Model and observation | Assessment |
  |---|---|---|---|---|---|---|
  | P1 / E1 | Typed IDs and source predicate | Increase, decrease, or unknown | Source and record ID | Citation or unavailable | Context and measured result | Supports, contradicts, null, indirect, or unverified |

- **Mechanistic explanation** — a short account with inline path, edge, and study references. Report graph fidelity and experimental support separately, including conflicting results, unresolved links, and the evidence needed to resolve them.

Before returning the report, verify that adjacent edges share the intended entity, every citation supports its attributed observation, and the conclusion preserves all material uncertainties. If no path survives review, report where the chain breaks.

## References

- [A knowledge graph-grounded framework for faithful mechanistic explanation in computational drug repurposing](https://pubmed.ncbi.nlm.nih.gov/43186569/). *Computers in Biology and Medicine*. 2027 Jan 1. PMID 43186569.
