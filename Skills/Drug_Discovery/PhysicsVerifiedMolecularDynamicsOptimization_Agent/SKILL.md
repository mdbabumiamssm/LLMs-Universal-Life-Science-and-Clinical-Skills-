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
name: 'physics-verified-molecular-dynamics-optimization'
description: 'Compare and optimize GPU molecular dynamics implementations using an independent physics verifier, energy and force agreement, temperature stability, energy conservation, and matched hardware timing.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Physics-Verified Molecular Dynamics Optimization

## Overview

Evaluate agent-assisted GPU molecular dynamics optimization by making independent physics verification a prerequisite for accepting a performance gain. The source finding describes optimization constrained by energy and force accuracy, temperature behavior, and energy conservation; it also reports that weak tests admitted incorrect implementations, motivating stronger checks. Produce a reproducible assessment with explicit limits on what was tested, rather than treating throughput as evidence of physical correctness. [Source finding](http://arxiv.org/abs/2612.15283v1)

## When to Use This Skill

- Compare acemd-engine, OpenMM, or a modified MD implementation on identical molecular systems and hardware.
- Evaluate GPU kernel, precision, neighbor-list, PME, or integration changes before accepting their speed improvements.
- Investigate a faster implementation that disagrees in forces, heats or cools unexpectedly, or exhibits energy drift.
- Prepare a reproducible benchmark protocol or assess whether published performance claims apply to a new workload.
- Audit an agent optimization loop for changes to its verifier, benchmark inputs, or accuracy criteria.

## Core Capabilities

1. **Verify availability, provenance, and execution prerequisites.**
   On 2026-12-10, the public acemd-engine repository and its MIT license file were accessible. Recheck both at execution time, pin the exact commit, and inspect the README, applicable repository instructions, build requirements, verifier, and input licenses before running commands. The engine license does not establish licensing for the complete ACEMD 5 package or bundled datasets. [Repository](https://github.com/acellera/acemd-engine) · [License](https://github.com/acellera/acemd-engine/blob/main/LICENSE)

   Use only build and check commands documented for that checkout. Its inspected README provides `python tools/check.py --quick` for a short check and `python tools/check.py` for the broader suite; these are conditional entry points after a successful documented build, not installation commands. Confirm flags in the pinned checkout and capture command lines, return codes, and logs. If the repository, license, GPU, dependencies, or test inputs are unavailable, return a blocked execution assessment with a concrete protocol; never invent results or substitute an unrelated package. [Execution documentation](https://github.com/acellera/acemd-engine/blob/main/README.md)

2. **Freeze the physical and numerical comparison contract.**
   Record topology and coordinate hashes, atom ordering, units, force field and water model, charges, box vectors, boundary conditions, constraints, masses and any mass repartitioning, nonbonded exclusions, cutoff and switching rules, long-range corrections, PME settings, integrator, timestep, precision, thermostat, and random seeds. Establish equivalent Hamiltonians and integration conditions across implementations before timing them. Explicitly record version-dependent defaults rather than writing only “OpenMM defaults.”

   Specify acceptance thresholds, units, reference calculation, sampling intervals, trajectory lengths, equilibration, and replicate policy before optimization. Obtain numerical limits from the pinned independent verifier or an explicitly defined research protocol; the abstract does not provide enough detail to reconstruct those limits. If limits or reference data are missing, report an incomplete protocol instead of choosing convenient tolerances after seeing candidate results.

3. **Protect an independent verifier.**
   Preserve verifier code, reference data, thresholds, and evaluation inputs outside the optimizer's writable area, with hashes checked before and after execution. Keep an unchanged baseline build. Restrict optimization changes to the authorized implementation and configuration space; reject test removal, reference substitution, tolerance relaxation, skipped force evaluations, and benchmark-specific detection.

   Use separate development and held-out configurations, including different snapshots and system sizes. When a loophole appears, have the independent evaluator add a physically motivated check, version the verifier, and rerun both baseline and candidate; do not compare pass results from incompatible verifier versions. Hashes detect changes but do not replace access separation.

4. **Measure energy and force agreement on identical states.**
   Evaluate candidate and reference at the same coordinates, box, parameters, and atom order. Use a documented converged reference, such as double-precision OpenMM with tightened and convergence-checked PME, and measure default-setting OpenMM error against that same reference when establishing an OpenMM-relative accuracy ceiling. Agreement with one default calculation alone does not prove equal accuracy relative to a converged reference.

   Report total and component potential-energy differences in consistent units, absolute and per-atom differences, force RMS error, maximum atomwise force error, and normalized force RMS error. Define force RMS as `sqrt(sum_i ||F_candidate_i - F_reference_i||^2 / N)` and normalized error as `sqrt(sum_i ||delta_F_i||^2 / sum_i ||F_reference_i||^2)`; mark normalization undefined when its denominator is zero. Do not silently remove energy offsets or omit failing components.

   Sample multiple configurations and verify forces actually applied during integration, not only an exposed energy/force query. Where appropriate, use independent finite-difference spot checks with step-size convergence and account for constraint impulses when interpreting momentum changes. Reject nonfinite values and record every failed check.

5. **Check temperature behavior and energy conservation separately.**
   For NVT trajectories, discard the declared equilibration interval and report temperature mean, fluctuations, trend, and uncertainty accounting for correlated samples or independent replicates. Compute kinetic temperature using the correct degrees of freedom after constraints and any center-of-mass removal; inspect relevant groups where a global average could hide unequal heating.

   For NVE trajectories, disable thermostat and barostat and track total kinetic plus potential energy at constant volume. Fit energy drift over time, report the slope with explicit units and per-atom normalization, and report bounded fluctuations and abrupt jumps. Compare candidate and baseline at the prescribed timestep and a smaller timestep to expose integration artifacts. Stable NVT temperature can conceal energy errors; thermostatted total-energy conservation is not an NVE test. Short successful trajectories remain preliminary evidence.

6. **Benchmark only physically eligible candidates under matched conditions.**
   Use the same GPU model and device, host, driver, CUDA environment, power and clock settings, precision, system, timestep, ensemble, trajectory length, and output cadence. Record software versions, compilation options, GPU memory use, and competing workloads. Warm up kernels and compilation, synchronize GPU work around timing, and state whether initialization, transfers, and file output are included.

   Alternate baseline and candidate runs on the same device, repeat measurements, and report individual timings plus a central estimate and variability. Convert simulated time to ns/day explicitly: `ns/day = simulated_ns * 86400 / wall_seconds`; calculate speedup as candidate throughput divided by baseline throughput. Report each system separately and label any aggregate and its weighting. Distinguish comparisons against an unchanged engine baseline, OpenMM, and OpenMM with cuPotential.

   Exclude failed physics configurations from accepted speed claims while retaining their measurements as failed experiments. Label configurations with pending checks as unverified. Do not hide changed masses, accuracy settings, or timesteps inside an apparent implementation speedup.

7. **Optimize iteratively and report bounded conclusions.**
   Profile a passing baseline, state one optimization hypothesis, implement a reviewable change, and rerun the independent checks before retaining it. Preserve the last passing implementation and revert or isolate candidates that fail. Retest held-out systems before claiming generalization; pursue further changes only within the authorized compute and time budget.

   The finding reports 3.8–4.4 times the speed of OpenMM and 1.22–1.32 times that of OpenMM with cuPotential for its tested solvated proteins at constant volume on matched hardware. Treat these as paper-reported results, not expected local gains. Any reproduction must document the original GPU, versions, systems, precision, timestep, and accuracy settings from the paper and accompanying artifacts, alongside deviations. Do not extrapolate to other ensembles, force fields, hardware, or free-energy workloads. [Source finding](http://arxiv.org/abs/2612.15283v1)

   Agreement in forces and short dynamics does not establish binding free-energy accuracy or adequate sampling. Such claims require a separate validated free-energy protocol and uncertainty analysis. Keep engine benchmarks distinct from end-to-end ACEMD 5 workflows.

### Fifteen-minute assessment workflow

- **Minutes 0–3:** Inspect availability and licenses, identify pinned builds and hardware, and freeze the comparison contract and verifier identity.
- **Minutes 3–10:** With prepared inputs and working builds, run the documented quick check and a bounded matched timing experiment only if physics checks pass. Inspect existing complete logs when rerunning would exceed the budget; label them as prior evidence.
- **Minutes 10–15:** Produce the assessment, including measured results, failures, missing prerequisites, and remaining validation. Stop bounded runs cleanly at the deadline and mark unfinished checks as pending.

The fifteen-minute deliverable is a valid assessment, which may be preliminary or blocked. It is not a promise to compile an engine, finish optimization, reproduce published benchmarks, or establish long-time dynamics in that interval. A quick-check pass cannot substitute for the full acceptance suite.

## Inputs / Outputs

**Inputs**

- Candidate source or binary and immutable baseline, with commits, build options, and dependency versions.
- Molecular systems, parameter files, initial states, seeds, unit conventions, and hashes.
- Independent verifier and converged reference data or a reproducible reference-generation protocol.
- Prespecified acceptance thresholds and sampling durations for energy, forces, NVT temperature, and NVE drift and fluctuations.
- Hardware access, benchmark scope, runtime budget, and authorized optimization boundaries.

**Outputs**

- Provenance and availability record, including repository and license evidence and exact executed commands.
- Reproducibility manifest covering system, software, hardware, settings, verifier hashes, and reference identity.
- Physics results table: system, check, metric, units, threshold and source, measured value, uncertainty where applicable, duration, and pass/fail/pending status.
- Benchmark table: system, implementation, physics eligibility, simulated duration, wall time, ns/day, repeat variability, and matched-baseline speedup.
- Optimization record linking each tested change to physics results, timings, and a retain/reject decision.
- Final status: `PASS` only for the entire declared acceptance scope; `FAIL` for any violated criterion; `INCOMPLETE` for pending checks; or `BLOCKED` for missing prerequisites. Include raw-log locations and next steps without promoting missing measurements to successes.

## References

- Gianni De Fabritiis and Stefan Doerr. [AI agents write the fastest GPU molecular dynamics engine, arXiv:2612.15283v1](http://arxiv.org/abs/2612.15283v1). Source finding; performance claims are scoped to its tested conditions.
- [acemd-engine repository](https://github.com/acellera/acemd-engine), [README and execution instructions](https://github.com/acellera/acemd-engine/blob/main/README.md), and [MIT license](https://github.com/acellera/acemd-engine/blob/main/LICENSE). Availability and license inspected on 2026-12-10; pin and recheck before use.
- [OpenMM repository](https://github.com/openmm/openmm). Reference implementation; record the exact version, numerical settings, and convergence checks used in each comparison.
