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
name: 'replix-peptide-replica-exchange'
description: 'Plan and assess GPU replica exchange workflows with Replix and ReplixDB for peptide conformations and interactions, including availability checks, sampling diagnostics, and force-field sensitivity.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Replix Peptide Replica Exchange

## Overview

Use this skill to prepare reproducible Replix simulation workflows or analyze available ReplixDB peptide ensembles. The source finding describes concurrent GPU replica exchange for distinct molecular systems and a large all-atom implicit-solvent dataset; this workflow emphasizes system isolation, sampling quality, and interpretation of peptide association. Treat the reported estimated 93% cost reduction relative to OpenMM / OpenMMTools as a study-specific claim, not a portable performance guarantee.

## When to Use This Skill

- Check whether Replix software and ReplixDB data are accessible and suitable for a peptide research task.
- Configure batches of independent peptide monomers or dimers for GPU replica exchange.
- Diagnose poor exchange, incomplete mixing, or uncertain convergence in peptide ensembles.
- Compare conformations, intermolecular contacts, point mutants, or force-field effects.
- Prepare reproducible simulation-derived features or sequence-aware dataset splits.

## Core Capabilities

1. **Verify availability and provenance.** Start from the versioned paper in References and follow its software and data availability links. Confirm repository identity, license, release or commit, installation instructions, GPU requirements, dataset release, schema, download size, and available checksums. Record access dates and distinguish verified resources from paper-reported availability. Do not guess repository URLs, package names, CLI options, force fields, or data formats. If access fails, return a blocked execution status with a usable preparation plan rather than claiming installation or analysis succeeded.

2. **Choose a bounded workflow.** Select preparation, existing-data analysis, or a small simulation pilot according to the request and available resources. Within 15 minutes, produce an availability report, validated system specification, and either a bounded pilot/analysis result or an explicit execution blocker. This time target does not promise production sampling or convergence. Before large downloads or runs, establish storage, GPU memory, runtime, and user-authorized compute limits; stop at the selected limit and preserve restart information where supported.

3. **Define independent molecular systems.** Build a manifest with stable system IDs, chain IDs and sequences, residue counts, termini, protonation assumptions, modifications, topology, starting coordinates, and random seeds. Treat a dimer as one interacting molecular system containing two chains. The reported dataset covers chains of 1–20 residues; verify actual coverage and supported chemistry before selecting records or extrapolating beyond that scope. Reject unsupported residues or missing parameters explicitly. Check atom ordering, bonds, charges, coordinate units, steric clashes, and consistency between topology and coordinates.

4. **Configure GPU replica exchange reproducibly.** Use the verified release documentation to specify force field, implicit-solvent model and parameters, integrator, time step, constraints, thermostat, temperature ladder, exchange interval, equilibration, production duration, reporting intervals, and checkpoints. Include any confinement or restraint potential and its parameters, especially for dimers. Keep each molecular system's exchange group separate: batching distinct sequences on one GPU does not authorize exchanges between different systems. Preserve mappings among system ID, thermodynamic state, replica/walker, and frame. Record GPU model, driver/runtime versions, numerical precision, seeds, and software versions.

5. **Pilot before scaling.** Run the smallest documented example or a representative small batch after minimization and equilibration. Verify finite energies and coordinates, stable integration, expected state assignments, output integrity, and memory usage. Log failed systems separately; investigate invalid geometry, parameters, or numerical instability before retrying. Scale batch size from measured resource use. If benchmarking, compare matched systems, force fields, sampling protocols, hardware, and output overhead, and report the measured timing or cost basis without importing the paper's savings estimate.

6. **Assess mixing and convergence separately.** Inspect neighboring-state exchange attempts and acceptance fractions, energy-distribution overlap, state occupancy, walker trajectories through the ladder, round trips, and bottlenecks for each system. Tune the ladder and exchange schedule only through documented controls; do not impose an unsupported universal acceptance threshold. Evaluate equilibration removal, observable autocorrelation, effective sample size, block stability, and agreement across independent seeds or starting structures. Exchange acceptance alone does not establish convergence. Mark short pilots and insufficiently sampled association/dissociation events as inconclusive, and report diagnostics per system rather than hiding failures in pooled averages.

7. **Analyze physically consistent ensembles.** Reconstruct target-temperature ensembles from exchange logs instead of treating a walker trajectory as a fixed-temperature trajectory. Combine states only with a justified reweighting method and sufficient overlap; otherwise analyze each state separately. Calculate per-chain radius of gyration, end-to-end distance where defined, secondary structure where supported, and conformational populations. For dimers, calculate interchain distance, residue contact maps, and association fractions using explicit atom selections, distance units, and contact definitions. Record sensitivity to contact thresholds and estimate uncertainty using correlated-data methods such as block analysis. Do not infer physical kinetics from replica-exchange trajectories.

8. **Compare conditions without confounding them.** Match sequence, termini, protonation, temperature, solvent treatment, restraints, and analysis definitions when comparing force fields or mutants. Keep force-field ensembles separate and report differences with sampling uncertainty; the finding reports substantial force-field sensitivity in compaction and association. For machine-learning datasets, split at the molecular-system or sequence-family level, keeping frames, replicate simulations, alternate force fields, close mutants, and swapped chain-order duplicates together as appropriate to prevent leakage. Retain source record IDs and exclusions.

9. **State interpretation limits.** Implicit solvent omits explicit water structure and dynamics and depends on the chosen continuum-solvent and electrostatic approximations. Do not assume specific ion effects, solvent-mediated contacts, membrane behavior, or physiological conditions are represented. Dimer association depends on confinement, effective concentration, finite-system effects, and sampling; contact frequency is not a binding affinity. Do not report a dissociation constant or standard binding free energy without the requisite volume, restraint, standard-state, and sampling treatment. Short-peptide ensembles do not establish therapeutic efficacy, cellular activity, or behavior of larger proteins; prioritize experimental or explicit-solvent checks for consequential conclusions.

## Inputs / Outputs

**Inputs**

- Research question and mode: availability review, preparation, pilot simulation, or existing-data analysis.
- Peptide sequences or dataset system IDs; chain pairing; chemical state and starting structures when available.
- Requested temperature, force field, solvent assumptions, exchange protocol, and analysis observables, with unknown values explicitly marked for resolution from documentation.
- Available GPU/software environment, storage and runtime limits, and accessible trajectories, topologies, exchange logs, and metadata for analysis.

**Outputs**

- Availability and provenance report with verified links, versions, access limitations, and license information.
- Validated system manifest and documented run specification, including all assumptions and unresolved parameters; executable commands only when verified against the selected release.
- Pilot or analysis summary with per-system status, numerical stability checks, mixing diagnostics, sampling limitations, and restart or next-run recommendations.
- Observable tables or plots when data are available, with system/state IDs, units, frame selection, uncertainty method, contact definitions, and force-field separation.
- A completion status distinguishing preparation complete, pilot complete, analysis complete, or execution blocked. Valid output identifies missing evidence and never presents unrun simulations, unavailable data, or untested convergence as results.

## References

- [Massively Parallel Simulation of Peptide Interactions — arXiv:2612.17267v1](http://arxiv.org/abs/2612.17267v1). Source finding for Replix and ReplixDB, submitted December 10, 2026. Follow the paper's availability statement to verify software and dataset locations at execution time.
