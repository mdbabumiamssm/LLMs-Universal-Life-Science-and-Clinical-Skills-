---
name: scientific-discovery-agents-2026
description: Design, evaluate, and operate agentic systems for biomedical and scientific discovery. Use when building or selecting agents for hypothesis generation, experiment planning, autonomous notebook analysis, lab-in-the-loop validation, pathology concept discovery, or multi-agent research workflows.
keywords:
  - scientific-discovery
  - biomedical-agents
  - hypothesis-generation
  - lab-in-the-loop
  - multi-agent
  - evaluation
measurable_outcome: Produce an evidence-grounded scientific agent plan with autonomy class, data/tool boundary, human checkpoint, validation endpoint, and rollback criteria within 2 hours.
metadata:
  author: MD BABU MIA
  version: "2026.05"
source_reliability:
  - source: primary_literature
    score: 1.0
    rationale: Workflow is grounded in Nature, Nature Methods, Nature Medicine, and Nature Biotechnology papers checked on 2026-05-22.
  - source: official_project_sources
    score: 0.97
    rationale: Operational framing is cross-checked against official Google DeepMind, FutureHouse, and Stanford Biomni project sources.
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Scientific Discovery Agents (2026)

Use this skill when the task is not just literature summarization, but a research loop that may generate hypotheses, choose analyses, propose experiments, execute notebooks, or interpret experimental results.

## Workflow

1. Classify the autonomy level: literature-only copilot, notebook/data-analysis agent, hypothesis generator, experiment planner, lab-in-the-loop agent, or clinical/pathology review assistant.
2. Define the scientific claim boundary before execution: hypothesis, in silico result, in vitro result, external validation, or clinical-grade evidence.
3. Bind each agent role to explicit tools, datasets, and stopping rules. Do not let a general agent silently become an experimental decision-maker.
4. Require human checkpoints at transitions from literature to experiment, from analysis to biological interpretation, and from model output to any clinical or therapeutic claim.
5. Evaluate against a specialist baseline: human expert, published analysis, benchmark task, ablation, or wet-lab validation endpoint.
6. Preserve a reproducibility package: prompt/config, model, tool versions, data snapshot, generated code/notebooks, citations, failed attempts, and reviewer decisions.

## May 2026 Landscape Signals

- **Co-Scientist**: multi-agent hypothesis generation built with Gemini, with biomedical validations including AML drug repurposing, liver fibrosis targets, and antimicrobial resistance mechanisms.
- **Robin**: FutureHouse lab-in-the-loop multi-agent system that couples literature search, experimental planning, data analysis, and updated hypotheses for experimental biology.
- **CellVoyager**: single-cell analysis agent that autonomously proposes and implements scRNA-seq notebook analyses and is evaluated on CellBench.
- **SPARK**: pathology-agent framework that uses language-mediated agents to generate biologically meaningful tumor-analysis concepts without additional model training.
- **Biomni**: general-purpose biomedical agent pattern for broad tool ecosystems, useful as an orchestrator only when task boundaries and validation gates are explicit.

## Core Capabilities

- **Clinical laboratory analytics evaluation (December 2026)**: use bounded tasks from the feasibility study: instrument-result extraction, correction-rate calculations/Shiny dashboards, PSA interference analysis, hemoglobin reference intervals, lymphoma case retrieval, and vitamin D/TSH seasonality. References were independently produced medical-director outputs/code and 18 analyst-authored SQL reports; one director also adjudicated quality. Execution used a deidentified warehouse subset, read-only SQL, Bash/Python/R tools, role-based access, restricted networking, configurable turn limits, and logged traces. Failures included unjustified cohort exclusions, unsuitable reference-interval estimation, incorrect correction definitions, and ambiguous SQL requirements. This single-expert, single-warehouse study supports feasibility, not clinical deployment validation; prospective operational and cross-site evaluation remain necessary. See PMID 43133822 in References.

  **Reproducibility and expert review protocol:** pin prompts, model/settings, tools, schema, and data snapshot; archive code, traces, outputs, and edits. Replay frozen tasks and compare result rows, aggregates, and statistical outputs with reviewed reference outputs, separating one-shot from corrected runs. Have a laboratory/domain expert inspect cohort rules, correction definitions, and discrepancies before accepting results; record unresolved differences and reviewer decisions. Temperature zero alone does not establish repeatability.

- **PoSyMed systems-biology orchestration (December 2026)**: assess human-supervised, typed DAG execution restricted to validated, published Tool-Store versions. Demonstrated integrations include DysRegNet, Spycone, MoSBi, MOFA2, BiCoN, SCANet, and SpliceDrift, alongside extraction, preprocessing, clustering, and regression tools. Interfaces include the web UI, dialogue assistance, REST API, MCP server, and WebSocket updates. Provenance links graph steps to tool/image versions, inputs, hyperparameters, outputs, logs, and execution states. Evaluation covered 20 tools with 33 configurations repeated five times, plus 10 workflows/12 executions spanning single-step, linear, branching, comparative, and split-and-merge patterns. Checks covered build/publication/execution, returned artifacts, graph validity, ordering, parameter binding, and repeatability. LLM evaluation used 120 questions (including 30 clarification cases), four models, tool-call and response assessment, and an LLM judge with manual corrections; it was not a comparative scientific-agent benchmark. See the [study](https://ai.jmir.org/2026/1/e99121).

### PoSyMed deployment and reproducibility

The current shared backend's development quickstart requires **Java 25 and Docker**, includes a Maven wrapper, and uses Quarkus Dev Services for databases and orchestration. Build with `./mvnw clean install`; module setup copies `.env.example` and `orch_secrets.env.example` into local configuration files and requires filling their secrets before `./mvnw compile quarkus:dev`. These are backend development requirements, not a verified standalone PoSyMed installation recipe; pin the source revision and consult its deployment documentation before provisioning the complete system. See the [backend README](https://github.com/FedLearnNet/Learning-APIs).

**Artifact-backed replay example (not executed here):** use the study's fetch–encode workflow, UciFetch → OneHotEncoding. Obtain `workflows/R3.pdf` and run folder `workflows/5/` from the [evaluation repository](https://github.com/SimonSuewerUHH/posymed-experiments). Record the repository commit; recover inputs, parameters, and tool versions from the report and step artifacts. On a configured PoSyMed instance, verify those published versions exist, reconstruct the documented mapping, and repeat execution while comparing intermediate/final outputs and logs with the archived artifacts. Report missing version/configuration information as a reproduction gap rather than substituting defaults. The repository supplies reports and step-wise inputs/outputs, not evidence that a fresh installation was reproduced here.

**Scope comparison:** for the options described above, route fixed, registered-tool analysis pipelines to PoSyMed; retain Co-Scientist for hypothesis-generation use cases, Robin for lab feedback loops, CellVoyager for autonomous notebook analysis, SPARK for pathology concepts, and Biomni for broader biomedical tool orchestration. This is a scope-based routing assessment, not a performance ranking. PoSyMed's documented execution boundary does not establish autonomous discovery, wet-lab control, or arbitrary tool installation.

## Guardrails

- Separate "agent proposed" from "experimentally validated" in every report.
- Do not present AI-discovered therapeutic candidates as clinically actionable without preclinical and clinical validation.
- Treat wet-lab, clinical, and patient-facing outputs as human-reviewed workflows, not autonomous deployment targets.
- For notebook agents, log executed code, environment, data hashes, and failed cells; reject hidden analysis steps.
- For multi-agent systems, track agent roles, messages, tool calls, critique/ranking decisions, and cost.
- For pathology and biomedical imaging, require cohort, scanner/site, leakage, and external-validation checks before deployment claims.

## Output Requirements

- State the autonomy class and allowed tools.
- State the scientific claim boundary and validation endpoint.
- State the human checkpoint and rollback trigger.
- Include citations or source IDs for every current-system claim.

## References

- [Biomedical Systems Biology Workflow Orchestration and Execution With PoSyMed: System Description and Evaluation Study — PubMed PMID 43118369](https://pubmed.ncbi.nlm.nih.gov/43118369/). JMIR AI, December 1, 2026. [Full text](https://ai.jmir.org/2026/1/e99121), doi:10.2196/99121.
- [PoSyMed evaluation artifacts and execution reports](https://github.com/SimonSuewerUHH/posymed-experiments).
- [Shared FL-Net/PoSyMed backend requirements and development quickstart](https://github.com/FedLearnNet/Learning-APIs).
- [A Feasibility Study Evaluating Agentic Artificial Intelligence for Clinical Laboratory Analytics Tasks — PMID 43133822](https://pubmed.ncbi.nlm.nih.gov/43133822/). J Appl Lab Med, December 4, 2026. [Full text](https://doi.org/10.1093/jalm/jfag192).
