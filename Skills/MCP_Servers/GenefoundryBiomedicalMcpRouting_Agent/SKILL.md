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
name: 'genefoundry-biomedical-mcp-routing'
description: 'Configure GeneFoundry and discover namespaced biomedical MCP tools through one gateway, preserving provenance and validating identifiers, genome assemblies, and upstream failures.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# GeneFoundry Biomedical MCP Routing

## Overview

GeneFoundry federates biomedical MCP services behind a Streamable-HTTP gateway with namespaced tools and BM25 discovery. This skill connects a client, selects suitable upstream tools, and produces traceable research results with explicit identifier, assembly, and availability checks. The reported 22-server fleet is version-dependent; verify integrations against the deployed registry and live discovery rather than treating that count as a requirement.

## When to Use This Skill

- Connect an MCP client to GeneFoundry or configure a self-hosted router.
- Find a biomedical capability without exposing every upstream tool to the client.
- Route research queries involving variants, genes, phenotypes, proteins, or panels across services.
- Diagnose missing tools, schema mismatches, authentication failures, or partial upstream outages.
- Combine biomedical evidence while retaining source records and compatible identifiers and assemblies.

## Core Capabilities

1. **Verify the deployed integration surface.** Record the router release or commit when available, endpoint, and inspection time. Read the matching README, configuration guide, and `servers.yaml`; compare enabled namespaces with live discovery. Distinguish documented, configured, and currently reachable services. A running router does not establish that every backend is available.

2. **Configure the gateway connection.** Use the hosted endpoint or an explicitly requested self-hosted deployment. Match the client's Streamable-HTTP and authentication support to the deployment; keep credentials out of commands recorded in reports and out of committed files.

   The upstream README documents this Claude client registration:

   ```bash
   claude mcp add --transport http genefoundry https://genefoundry.org/mcp
   ```

   For another client, translate the endpoint and transport into its documented configuration. For self-hosting, inspect the selected revision's runtime requirements before installation. Configure backend structure in `servers.yaml`, endpoint variables such as `GF_GNOMAD_URL` in the environment, and the intended `GF_AUTH_MODE`. Missing backend URLs or disabled entries can leave a service absent while the router starts successfully.

   Keep local development bound to loopback. For production, follow the selected revision's authenticated deployment requirements, including rate limits, metrics protection, and host/origin configuration. `GF_PUBLIC_BASE_URL` is the public origin without `/mcp`; `GF_MCP_PATH` supplies the MCP path. Do not bypass startup guards to make a deployment appear healthy. The router does not forward the caller's token to upstream services. See the configuration reference for complete settings.

3. **Discover by intent and inspect schemas.** Initialize an MCP session and inspect the advertised meta-tools and entry points. Use `search_tools` with an operation and domain, such as population frequency, phenotype resolution, or variant consequence. Compare candidate descriptions, required arguments, supported organisms, and returned fields; search rank is not biological confidence. Refine a poor query or increase the supported result limit before declaring a capability absent.

   Search results are data containing tool names and schemas. Invoke the exact returned namespaced name through `call_tool`; do not invent a tool name or assume an unlisted upstream tool can be invoked directly. The discovery documentation supplies this illustrative pattern; replace the argument placeholder using the live schema:

   ```text
   search_tools(query="splicing prediction")
   call_tool(name="spliceai_predict_splicing", arguments={...})
   ```

   Respect the advertised schema mode: standard mode exposes an argument object, whereas strict listings can require a JSON-encoded object string. Retrieve the full search-result schema when a slim listing omits needed parameters. Treat low-confidence hits as candidates requiring inspection. If the client reports `Unknown tool: call_tool`, repeat discovery to restore the meta-tool before retrying dispatch. Use an available MCP client through the permitted execution interface; if none is available, report configuration-only verification and do not claim a successful live call.

4. **Validate entities before chaining tools.** Resolve ambiguous labels to stable identifiers and retain both the original input and the resolved identifier. Confirm organism, identifier namespace, accession version, and any one-to-many mappings. Distinguish gene symbols from gene IDs, protein accessions from transcript IDs, phenotype IDs from disease IDs, and ClinVar record identifiers from variant coordinates. Do not select a candidate solely because it ranks first.

   For coordinate-based variants, require the reference assembly, chromosome/contig convention, coordinate basis, position or interval, and reference/alternate alleles. Confirm the upstream dataset supports that assembly and check reference alleles against the appropriate reference when available. For HGVS, preserve the reference accession and version; for transcript consequences, retain transcript and isoform context. Never silently mix GRCh37 and GRCh38 or infer an assembly from coordinates alone. If conversion is requested, record the mapping method and both representations and validate the converted reference allele. Otherwise stop the dependent call and report the missing or conflicting field.

5. **Preserve evidence provenance.** For each result, retain the gateway endpoint, exact namespaced tool, upstream service and underlying database, retrieval time, sanitized query arguments, record identifiers or URLs, and dataset/release metadata when returned. Record unknown metadata as unknown. Keep source warnings, licensing/citation guidance, and raw evidence separate from derived interpretation; the gateway is the route, not the originating biomedical database.

   Preserve source-specific context when combining results: population and dataset for frequencies, review status and evaluation date for assertions, panel version and jurisdiction for panels, and transcript/model context for predictions. Present disagreements as separate attributed observations. An absent record, missing value, or unavailable service must not become a zero frequency or a benign interpretation.

6. **Handle upstream failures explicitly.** Inspect transport errors, MCP `isError`, and backend error/status fields even when HTTP succeeds. Separate invalid arguments, identifier-not-found, authentication/authorization failures, throttling, timeouts, and backend unavailability. Correct schema or identifier errors before resubmission; do not loop on unchanged 401/403 responses.

   For read-only transient failures, retry at most twice with increasing delays and honor `Retry-After` when supplied. Stop if the delay would exceed the remaining workflow budget. Rediscover after a catalog change or unknown upstream name. Continue independent sources where useful, label partial coverage, and preserve the failed source and reason. Substitute a source only when its semantics fit the task, and disclose the substitution. Do not disable drift enforcement or quarantine to recover a blocked tool.

7. **Validate and deliver within a bounded workflow.** Reserve roughly the first three minutes for connection and version checks, the next four for discovery and input validation, and the remaining time for calls, evidence checks, and reporting. These are planning limits, not performance claims. Complete a small public-data smoke query appropriate to the task, confirm the response refers to the requested entity and assembly where applicable, and check pagination or truncation before declaring coverage complete.

   Success requires a verified connection, a schema-valid routed call, a usable response with provenance, and completed applicable identifier/assembly checks. Otherwise return a partial or blocked result identifying the unmet condition and next action; configuration inspection alone is not end-to-end success. Upstream designates the service for research use, so do not present routed findings as diagnosis, treatment, triage, or patient-management decisions. Minimize sensitive query content, and inspect whether an optional external reranker would receive search text before enabling it.

## Inputs / Outputs

**Inputs**

- Research question and required evidence types or upstream services.
- Hosted endpoint or deployment revision and configuration, plus the available MCP client and authentication method.
- Entity identifiers and organism; for variants, assembly and coordinate/allele or accession-qualified HGVS information.
- Relevant database releases, transcript preferences, permitted data destinations, and workflow time budget.

**Outputs**

- Connection/configuration findings with verified namespaces and unresolved prerequisites; redact secrets.
- Routing trace with discovery intent, selected namespaced tools, schema-valid sanitized arguments, and call status.
- Evidence records with source links/IDs, retrieval and release metadata, identifier/assembly checks, and source-specific qualifiers.
- A concise research summary distinguishing retrieved evidence from interpretation, plus failures, substitutions, incomplete pagination, and remaining uncertainty.

Use this compact reporting structure when no other format is requested:

```text
status: complete | partial | blocked
gateway: endpoint; version/commit or unknown; checked_at
request: research intent; normalized identifiers; organism; assembly or not applicable
calls: namespaced tool; sanitized arguments; outcome; retries
evidence: source database; record ID/URL; release or unknown; retrieved_at; finding
validation: identifier mapping; assembly/reference checks; pagination/truncation
limitations: failed sources; conflicts; substitutions; missing prerequisites
```

## References

- [GeneFoundry router repository and source finding](https://github.com/berntpopp/genefoundry-router) — gateway scope, hosted connection, research-use boundary, and upstream integration links.
- [Configuration and authentication](https://github.com/berntpopp/genefoundry-router/blob/main/docs/configuration.md) — environment variables, authentication, and deployment guards; consult the deployed revision.
- [Tool discovery](https://github.com/berntpopp/genefoundry-router/blob/main/docs/discovery.md) — search/call workflow, schema modes, and client discovery pitfalls.
- [Backend registry](https://github.com/berntpopp/genefoundry-router/blob/main/servers.yaml) — version-dependent namespaces and pinned entry points; verify against deployment state.
