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
name: 'post-gwas-causal-evidence-integration'
description: 'Harmonize GWAS and QTL summary statistics, check ancestry and LD compatibility, and compare Mendelian randomization, colocalization, and TWAS evidence to identify unresolved conflicts at a locus.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Post-GWAS Causal Evidence Integration

## Overview

Evaluate whether genetic evidence supports a proposed link between a molecular trait and a GWAS outcome. Mendelian randomization (MR) estimates an effect under instrumental variable assumptions, colocalization assesses signal sharing, and a transcriptome-wide association study (TWAS) tests association with genetically predicted expression. Use their agreement and discrepancies to prioritize hypotheses while retaining uncertainty about mediation.

## When to Use This Skill

- Prioritize candidate genes or tissues at a GWAS locus using expression quantitative trait loci (eQTLs).
- Assess whether an MR estimate could reflect distinct variants in linkage disequilibrium (LD).
- Investigate a TWAS association that disagrees with MR or lacks clear colocalization support.
- Audit existing results for allele, ancestry, reference panel, or sample overlap problems before combining them.

## Core Capabilities

1. **Define the comparison.** Specify the outcome and its coding, exposure and units, gene or transcript ID, tissue, ancestry stratum, genome build, and locus boundaries. Record cohort overlap across GWAS, QTL, and expression training samples as known, absent, or unknown. Prespecify the instrument selection rule, regional windows, priors, and multiple-testing families before inspecting results.

2. **Verify the analysis environment.** Check the selected release against its upstream documentation and dependency manifest. Record versions and confirm that required packages load and reference files are readable. For R workflows, check `TwoSampleMR` for MR and `coloc` with `susieR` for multi-signal analysis. For FUSION, check the association script's imports, including `here` and `optparse`, its PLINK reader, chromosome-specific reference files, weight index, and model files. Mark a blocked analysis as unavailable and continue with valid branches.

3. **Harmonize summary statistics.** Preserve original identifiers and alleles. Map to one assembly, verify reference bases after coordinate conversion, normalize indels, and match by chromosome, position, reference, and alternate allele. Resolve duplicate keys or exclude conflicting records. Check finite effects, positive standard errors (SEs), and valid frequencies and P values.

   - Convert odds ratios to log odds and verify that SEs use the same scale. Align each comparison to one effect allele. On a biallelic effect-allele swap, negate beta and Z, replace effect allele frequency (EAF) with `1 - EAF`, and retain the SE.
   - Resolve palindromic A/T and C/G variants only with reliable strand information or informative frequencies from comparable populations. Exclude unresolved variants. Record counts and reasons for every exclusion or flip.
   - Retain dense regional data for colocalization and model variants for TWAS. Apply instrument selection and LD clumping only to the MR subset.

4. **Check LD compatibility per analysis.** Compare each study's ancestry composition, build, variant coverage, and allele frequencies with its proposed panel. Record panel release, population, sample size, and any mismatch. Use ancestry-stratified results when a single panel poorly represents a pooled study. Defer affected LD-dependent tests if no defensible match exists.

   For signed LD, align matrix rows and columns to the exact variant order and coded alleles of the statistics. Reversing a genotype coding reverses both its row and column signs. Verify symmetry and unit diagonal. Squared correlations discard the signs needed for fine-mapping and prediction.

5. **Estimate the MR effect.** Select instruments from exposure associations independently of the outcome. Document the cis window when relevant, clumping parameters, and per-variant strength using the approximate single-variant F statistic `(beta_exposure / SE_exposure)^2`. Assess relevance, independence from confounders, and whether pathways outside the exposure could affect the outcome. Flag weak instruments, population structure, and sample overlap.

   Use the Wald ratio `beta_outcome / beta_exposure` for one valid instrument or inverse-variance weighting for several independent instruments. Model residual correlation with an LD-aware estimator if retaining correlated instruments. Report effect units, confidence interval, P value, and instrument count. Where estimable, examine heterogeneity, leave-one-out influence, and sensitivity to horizontal pleiotropy. A single instrument cannot support cross-instrument diagnostics.

6. **Test for shared signals.** Compare the dense intersection of QTL and GWAS variants across the same region without filtering by significance. Report coverage for each trait and whether both lead variants remain. Supply trait type, beta, `varbeta = SE^2`, and the required sample and phenotype information. Validate both datasets with `coloc::check_dataset`.

   Use `coloc.abf` when at most one causal variant per trait is plausible in the region. For multiple signals, use `coloc.susie` with study-specific signed LD and check convergence and credible sets. Report posterior probabilities H0–H4 per comparison, priors, and sensitivity to plausible prior changes. H3 favors distinct causal variants and H4 favors a shared variant. If H0–H2 dominate, evidence for association in both traits is limited. A low H4 alone cannot establish distinct signals.

7. **Evaluate predicted expression.** Match the tissue, gene annotation, model training ancestry, and genome build to the question. Align signed GWAS Z scores, prediction weights, and LD alleles. Check model validation metrics, weighted variant coverage, and any imputation of missing statistics. Record failed models separately. Report TWAS Z, nominal P value, and adjustment across the declared gene–tissue tests. Examine correlated predictors for neighboring genes before attributing a signal to one transcript.

8. **Reconcile the evidence.** Join results by outcome, exposure, gene, tissue, ancestry, locus, and signal where resolved. Keep genome-wide exposure MR separate from locus-specific estimates. Compare MR and TWAS signs only for the same expression trait and outcome orientation. Colocalization supplies no effect direction. Record shared samples and reused summary statistics so agreement is not counted as independent replication.

   | Observed pattern | Interpretation and follow-up |
   | --- | --- |
   | Aligned expression MR and TWAS with robust H4 support | Prioritize the hypothesis. Check whether pleiotropy or co-regulation could explain the shared signal. |
   | MR or TWAS association with robust H3 support | Flag possible LD confounding. Compare signal pairs after accounting for multiple causal variants. |
   | Opposite directions for comparable expression results | Recheck allele flips, outcome coding, tissue, model weights, and signal identity. Retain any unexplained discrepancy. |
   | Sparse coverage, weak instruments, or missing models | Mark the affected comparison inconclusive or unavailable. Identify the additional data needed to resolve it. |

   Avoid combining P values, counting votes, or inferring mediation from agreement alone. For each unresolved conflict, state which assumption is in doubt and which check or dataset could distinguish the competing explanations.

## Inputs / Outputs

**Inputs**

- GWAS and exposure or QTL summary statistics with variant coordinates, alleles, effect scale, beta and SE or compatible signed statistics, EAF, P value, sample size, and study metadata. Include case fraction for binary traits and phenotype standard deviation for quantitative traits when required.
- Locus definitions, ancestry and cohort descriptions, gene and tissue identifiers, compatible LD resources, and expression prediction weights or existing method outputs with provenance.
- Analysis settings and any supplied quality criteria. Document missing fields and identify which comparisons they prevent.

**Outputs**

- A harmonization and compatibility report with source versions, transformations, variant counts, exclusions, sample overlap, LD panel decisions, and software settings.
- An evidence table with one row per comparison, method-specific estimates and uncertainty, posterior probabilities, diagnostics, and test status. Link results spanning several signals to their original scope.
- A concise interpretation for each hypothesis with supporting evidence, unresolved inconsistencies, limitations, and the next discriminating check. Distinguish a completed test with weak evidence from an unavailable test.
- Before delivery, reconcile retained and excluded counts, confirm unique comparison keys, verify that each reported H0–H4 vector sums to one within rounding, and trace every conclusion to its supporting rows.

## References

- [postgwas-skills source repository](https://github.com/zoebischuribe-cloud/postgwas-skills)
- [Guidelines for performing Mendelian randomization investigations](https://pubmed.ncbi.nlm.nih.gov/32760811/) and [TwoSampleMR](https://github.com/MRCIEU/TwoSampleMR)
- [Bayesian colocalization using summary statistics](https://pubmed.ncbi.nlm.nih.gov/24830394/), [multiple causal variants](https://pubmed.ncbi.nlm.nih.gov/34587156/), and [coloc](https://github.com/chr1swallace/coloc)
- [Summary-based TWAS](https://pubmed.ncbi.nlm.nih.gov/26854917/), [FUSION](https://github.com/gusevlab/fusion_twas), and [interpretation of TWAS results](https://pubmed.ncbi.nlm.nih.gov/37676898/)
