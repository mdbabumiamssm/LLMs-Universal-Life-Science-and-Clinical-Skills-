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
name: 'medical-imaging-reader-error-overlap'
description: 'Compare shared false negatives and the fraction of misses caught by a second reader in AI–AI and human–AI medical imaging pairs using matched operating points and patient-level resampling.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Medical Imaging Reader Error and Complementarity Analysis

## Overview

Evaluate independent readings of the same medical images offline to identify abnormalities that both readers miss. Measure how often a second reader catches the first reader’s misses and how much the pair’s overlap exceeds the expectation under independent errors. Use these estimates to select reader pairs for prospective evaluation.

## When to Use This Skill

- Compare a human and an AI as potential second readers after the same first reader.
- Check whether two AI systems with similar sensitivity miss the same cases or lesions.
- Investigate variation in shared misses across datasets, modalities, abnormality types, model families or training sources.

## Core Capabilities

1. **Define the evaluation cohort.** Specify the target abnormality, eligible examinations, reference standard and unit of analysis before inspecting errors. Keep case and lesion analyses separate. Flag readers who contributed to the reference and use an independent adjudication when available. Without a defensible reference, report disagreement only.

2. **Align readings to the reference.** Join by dataset, patient, examination and abnormality. For case analysis, apply the same prespecified rule for combining views for every reader. For lesion analysis, match each reader’s marks separately to same-class reference lesions using a fixed spatial criterion and deterministic one-to-one assignment. Count an unmatched reference lesion as a miss only for a completed read. Track missing reads, abstentions, duplicates and indeterminate labels separately. Restrict each comparison to units evaluable by all readers involved.

3. **Match operating points.** For case analysis, calculate the false positive rate as false positive cases divided by reference-negative cases. Use a patient-disjoint calibration set to select AI thresholds against a common target, such as a human reader’s false positive rate. Freeze thresholds before testing. For localization, compare unmatched marks per examination at a common target. Report achieved test rates and any mismatch. If negatives or adjustable scores are unavailable, label comparisons at the observed operating points as unmatched.

4. **Count shared and directional misses.** Within each dataset, modality and abnormality type, tabulate reference-positive units for first reader A and partner B. A detection must refer to the same target unit for both readers.

   | A / B | B detected | B missed |
   |---|---:|---:|
   | A detected | n00 | n01 |
   | A missed | n10 | n11 |

   Let `N = n00 + n01 + n10 + n11`, `mA = n10 + n11` and `mB = n01 + n11`. Report each fraction with its numerator and denominator. Mark zero-denominator estimates as undefined.

   | Measure | Calculation |
   |---|---|
   | Shared false negatives and shared miss rate | `n11` and `n11 / N` |
   | Expected shared miss rate under independence | `(mA / N) × (mB / N)` |
   | Excess shared miss rate | Observed shared miss rate minus expected rate |
   | B misses given A missed, and B catches given A missed | `n11 / mA` and `n10 / mA` |
   | A misses given B missed, and A catches given B missed | `n11 / mB` and `n01 / mB` |

   Verify that each defined pair of conditional rates sums to one. Swapping readers must preserve shared and excess miss rates. A positive excess indicates more overlap than expected from the two marginal miss rates in that stratum. Differences in case difficulty can also produce excess overlap.

5. **Compare partners on the same units.** Hold the first AI reader fixed. Subtract the AI partner’s catch fraction from the human partner’s catch fraction on that first reader’s misses. A positive difference favors the human partner. For excess shared misses, subtract the human–AI estimate from the AI–AI estimate. A positive difference indicates greater AI–AI overlap. Repeat with a fixed human first reader when comparing human–AI with human–human pairs. Record reader order, model family, developer and training source where known. State how pairs are weighted in any summary.

6. **Estimate uncertainty by patient.** Sample patient IDs with replacement within each independent cohort, drawing the original number of patients. Carry all examinations, lesions, reader outputs and strata for each sampled patient together, preserving repeat draws. Use the same draw for all pairs and recompute rates, summaries and paired differences in every replicate. Report percentile confidence intervals at the chosen level, the seed, replicate count and number of valid replicates per estimate. Flag sparse strata and withhold unstable intervals. Without patient linkage, omit patient-level intervals. These intervals describe patient sampling for the evaluated readers.

## Inputs / Outputs

**Inputs**

- De-identified patient and examination IDs, dataset, modality, abnormality labels, reference status, and lesion IDs and locations for localization tasks.
- Reader IDs and types, read completion status, binary decisions or scores, and localized marks when applicable.
- Calibration and test assignments, operating targets or fixed thresholds, matching rules, planned pairings and resampling settings.

**Outputs**

- A cohort audit with patient counts, positive and negative unit counts, exclusions by reason, reference provenance, thresholds and achieved false positive burden.
- A table for each stratum and reader pair with the four cell counts, shared and expected miss rates, excess overlap, directional miss and catch fractions, and confidence intervals.
- A paired comparison table with signed differences and intervals, plus a brief interpretation of which partners catch complementary misses and where the evidence is inconclusive. Keep the conclusions limited to the evaluated cohorts and readers. Offline overlap alone cannot establish that replacing a reader is safe.

## References

- [AI readers of medical images share more misses with each other than with human readers](http://arxiv.org/abs/2612.35396v1) (arXiv:2612.35396v1).
