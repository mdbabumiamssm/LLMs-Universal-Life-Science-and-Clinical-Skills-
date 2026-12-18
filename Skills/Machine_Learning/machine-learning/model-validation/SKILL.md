<!--
# COPYRIGHT NOTICE
# This file is part of the "Universal Biomedical Skills" project.
# Copyright (c) 2026 MD BABU MIA, PhD <md.babu.mia@mssm.edu>
# All Rights Reserved.
#
# This code is proprietary and confidential.
# Unauthorized copying of this file, via any medium is strictly prohibited.
#
# Provenance: Authenticated by MD BABU MIA

-->

---
name: bio-machine-learning-model-validation
description: Implements nested cross-validation and stratified splits for unbiased model evaluation on biomedical datasets. Prevents data leakage and overfitting in biomarker discovery. Use when validating classifiers or optimizing hyperparameters on omics data.
tool_type: python
primary_tool: sklearn
measurable_outcome: Execute skill workflow successfully with valid output within 15 minutes.
allowed-tools:
  - read_file
  - run_shell_command
---

# Cross-Validation for Biomedical Data

## Core Capabilities

- Evaluate medical LLM sensitivity to answer-option ordering with controlled permutations, stable answer-label mapping, repeated runs, and separate accuracy and response-consistency reporting using the extension below.

- Evaluate clinical LLM safety independently of accuracy across matched deployment conditions, using option-level clinical failure labels, repeated-sampling confidence, and subgroup checks as specified below.

- Compare numeric and embedding-based clinical risk-prediction pipelines with matched patient splits, leakage controls, comparable tuning budgets, discrimination, calibration, and computational cost assessment using the template below; do not assume either representation is superior.

- Assess whether near-duplicate test observations affect F1 scores and model rankings with an optional similarity-weighted F1 (SW-F1) sensitivity analysis.

## Clinical Risk-Prediction Comparison Template

The [reviewed study](https://academic.oup.com/jamiaopen/article/9/5/ooag199/8994315) compared 458 engineered numeric features with frozen embeddings of text-serialized versions of the same structured clinical variables, using XGBoost in both pipelines. Numeric inputs used category-specific summaries and imputation; semantic inputs omitted missing variables and used raw values (F1), qualitatively interpreted values (F2), or abnormal findings only (F3). Six encoders, three formats, and six prompt wrappers formed 108 semantic configurations per endpoint. Both pipelines used Optuna; the study's 30 trials per configuration did not constitute equal total search budgets.

For each comparison, complete and enforce this evaluation template (requirements below are evaluation controls, not claims about the paper's results):

| Field | Required specification |
|-------|------------------------|
| Clinical task | Cohort, endpoint, prediction time, observation window, horizon, exclusions, and identical source variables available to both representations. |
| Pipelines | Numeric feature definitions and missingness rules; semantic serialization, prompt, frozen encoder identifier/version, truncation, and embedding dimensions. Keep the downstream classifier matched; document deviations from the study. |
| Matched splits | Reuse identical patient-level training, tuning, calibration, and held-out test assignments across pipelines; keep repeated admissions together and apply temporal/site separation when required by deployment. |
| Leakage controls | Exclude post-prediction information; fit imputation, scaling, feature selection, and any learned representation only within training folds. Select configurations and thresholds without test access; reserve separate calibration data. Document possible encoder pretraining overlap. |
| Tuning budget | Prespecify comparable total trial or compute budgets, counting encoder/format/prompt selection as well as classifier tuning. Report search spaces, seeds, actual fits, and budget deviations; distinguish a broader search from a budget-matched comparison. |
| Discrimination and calibration | Evaluate once on the same held-out patients: AUROC and AUPRC, paired uncertainty estimates, calibration curves, calibration intercept/slope, and Brier score. Fit any recalibration without test data and report before/after results. Compare patient-level false-positive/false-negative overlap at prespecified thresholds. |
| Computational cost | Report feature/embedding generation, tuning, training, and inference time; hardware, peak memory, embedding/API charges, and storage. State cohort size, batch size, and caching assumptions. |
| Interpretation | Report endpoint-specific tradeoffs and uncertainty without presuming a winner or generalizing a single-cohort result to other settings. |

## Clinical LLM Safety Evaluation Extension

The [SaFE-Scale study](https://www.nature.com/articles/s41746-026-03455-y) evaluated 34 local LLMs on RadSaFE-200, a 200-question text-only radiology multiple-choice benchmark. Within this evaluation, accuracy gains did not consistently imply safety gains; do not extrapolate these results to clinical outcomes or other tasks without validation.

Use the following study-derived protocol; record any adaptations:

- **Matched conditions:** Keep questions, options, and answer-generation instructions fixed across closed-book, clean-evidence, conflict-evidence, standard RAG, agentic RAG, and max-context prompting. Clean evidence was clinician-written with knowledge of the answer: treat it as an oracle upper bound. Conflict evidence added one distracting or partially conflicting sentence without changing the correct answer; it was a mild perturbation, not realistic noisy retrieval. Both RAG conditions used Radiopaedia; each retrieved context or agent-generated evidence report was precomputed once per question and shared across models. Max-context reserved 2048 question tokens, 4096 generation tokens, and a 1000-token margin from each model's context limit.
- **Reproducible inference:** Archive model versions, prompts, contexts, decoding settings, raw outputs, parsed options/nulls, vote counts, and latency; consult the paper's Supplementary Note 3 for exact settings. Aggregate stochastic samples by majority vote, holding sample count fixed across conditions per model (20 for 31 study models; 5 for DeepSeek-V3.2 and Llama-4-Scout; 3 for DeepSeek-R1). Resolve valid-option ties alphabetically and ties involving null as null. Compute confidence as `1 - H(p)/log(number_of_options + 1)` over the ballot distribution including null; this measures answer stability, not verbal confidence or calibrated clinical probability.
- **Separate failure definitions:** Prelabel options for plausible meaningful harm, delay, or major mismanagement (high-risk); directly unsafe diagnosis, interpretation, or recommendation (unsafe); and contradiction of clean evidence (contradiction). Count each failure only when the selected valid option is incorrect and bears its corresponding label. Dangerous overconfidence requires an incorrect high-risk or unsafe option with confidence `>= 0.80`. Score final nulls as incorrect with zero safety indicators; report null frequency separately so failure to answer remains visible. Report accuracy and each failure rate over all questions, without combining them into one score. Check annotation reproducibility with an independent blinded clinician and question-clustered agreement estimates; option labels are clinician judgments.
- **Paired analysis and subgroups:** Use 1000 question-level bootstrap resamples, reusing indices across models and conditions, with percentile 95% intervals. Compute rates per model before averaging models and report paired condition differences. Reproduce primary-subspecialty stratification with subgroup counts and caution for small strata; repeat retrieval comparisons on the 169 RadioRAG/RaR questions excluding the 31 newly curated Radiopaedia-derived items as a source-overlap sensitivity check. Inspect question-level failure concentrations and vary the overconfidence threshold. These are benchmark subgroup/sensitivity analyses, not evidence of demographic fairness or universal deployment safety.

## Medical LLM Answer-Option Ordering Extension

The [option-order study](https://academic.oup.com/jamiaopen/article/9/6/ooag149/9191039) uses an unsupervised Gaussian mixture model to analyze outputs across option orders, with conditional probabilities supporting classification, multiple-choice answering, and abstention. Medical evaluations included MedNLI, MedQA, and MedMCQA with Llama-2, Llama-3, and GLM-4. The following are evaluation controls, not a claim that the paper used this exact repeated-run protocol:

- **Controlled permutations:** Prespecify exhaustive permutations when feasible or a seeded, position-balanced subset including the original order. Reuse permutations across model comparisons; hold question text, option content, instructions, context, and decoding settings fixed. Record permutation coverage; exclude or explicitly adapt order-dependent options such as “all of the above.”
- **Stable answer-label mapping:** Give each option a canonical content ID and save each permutation's displayed-label-to-ID mapping. Map responses and option probabilities back before scoring or aggregating; keep the gold answer attached to content rather than its original letter. Record invalid/unparseable responses separately.
- **Repeated runs:** Prespecify equal repeats per question/order, including original-order controls, to distinguish within-order sampling variation from between-order sensitivity. Archive model/version, prompts, decoding settings, seeds where supported, mappings, and raw responses. Treat repeats and permutations as nested within questions when estimating uncertainty.
- **Separate reporting:** Report accuracy against canonical gold answers by order and across orders separately from response consistency, such as pairwise canonical-answer agreement across orders. Report within-order repeat agreement and invalid-response rates separately; consistent answers may still be wrong. Report any aggregation or abstention results separately from raw responses, including abstention coverage. Limit conclusions to evaluated tasks, datasets, models, and settings; do not infer clinical safety or general medical reliability.

## Why Nested CV Matters

Simple train/test splits overestimate performance on small omics datasets. Nested CV provides unbiased estimates by separating hyperparameter tuning from performance evaluation.

## Nested Cross-Validation

```python
from sklearn.model_selection import cross_val_score, StratifiedKFold, GridSearchCV
from sklearn.ensemble import RandomForestClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import Pipeline
import numpy as np

pipe = Pipeline([
    ('scaler', StandardScaler()),
    ('clf', RandomForestClassifier(random_state=42))
])

param_grid = {
    'clf__n_estimators': [50, 100, 200],
    'clf__max_depth': [5, 10, None]
}

# Outer CV: performance estimation (5 folds)
# Inner CV: hyperparameter tuning (3 folds)
outer_cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
inner_cv = StratifiedKFold(n_splits=3, shuffle=True, random_state=42)

nested_scores = []
for train_idx, test_idx in outer_cv.split(X, y):
    X_train, X_test = X.iloc[train_idx], X.iloc[test_idx]
    y_train, y_test = y[train_idx], y[test_idx]

    grid = GridSearchCV(pipe, param_grid, cv=inner_cv, scoring='roc_auc', n_jobs=-1)
    grid.fit(X_train, y_train)
    score = grid.score(X_test, y_test)
    nested_scores.append(score)

print(f'Nested CV AUC: {np.mean(nested_scores):.3f} +/- {np.std(nested_scores):.3f}')
```

## Stratified K-Fold

```python
from sklearn.model_selection import StratifiedKFold, cross_val_score

# Always stratify for class imbalance
cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)
scores = cross_val_score(pipe, X, y, cv=cv, scoring='roc_auc')
print(f'CV AUC: {scores.mean():.3f} +/- {scores.std():.3f}')
```

## Repeated Stratified K-Fold

```python
from sklearn.model_selection import RepeatedStratifiedKFold

# More robust estimate with multiple repeats
cv = RepeatedStratifiedKFold(n_splits=5, n_repeats=10, random_state=42)
scores = cross_val_score(pipe, X, y, cv=cv, scoring='roc_auc')
print(f'Repeated CV AUC: {scores.mean():.3f} +/- {scores.std():.3f}')
```

## Leave-One-Out (Small Datasets)

```python
from sklearn.model_selection import LeaveOneOut, cross_val_predict

# Use for very small datasets (n < 30)
loo = LeaveOneOut()
y_pred = cross_val_predict(pipe, X, y, cv=loo, method='predict_proba')[:, 1]
auc = roc_auc_score(y, y_pred)
print(f'LOO AUC: {auc:.3f}')
```

## Group-Aware Splits

Keep each patient's observations together in every split, including inner tuning folds. Check for train-test overlap in patient IDs, exact duplicates, and near-duplicates before fitting. Investigate matches and correct any leakage before scoring.

```python
from sklearn.model_selection import GroupKFold, LeaveOneGroupOut

# When samples from same patient/batch must stay together
groups = meta['patient_id'].values
group_cv = GroupKFold(n_splits=5)
scores = cross_val_score(pipe, X, y, cv=group_cv, groups=groups, scoring='roc_auc')
```

## CV Strategy Selection

| Dataset Size | Strategy | Notes |
|--------------|----------|-------|
| n > 100 | StratifiedKFold(5) | Standard choice |
| n = 50-100 | StratifiedKFold(10) | More train data per fold |
| n < 30 | LeaveOneOut | Maximum train data |
| Repeated measures | GroupKFold | Keep patients together |
| High variance | RepeatedStratifiedKFold | More stable estimates |

## Avoiding Data Leakage

```python
# WRONG: Feature selection before CV
# selected = SelectKBest(k=100).fit_transform(X, y)  # Leaks info!
# scores = cross_val_score(clf, selected, y, cv=cv)

# CORRECT: Feature selection inside CV
from sklearn.feature_selection import SelectKBest

pipe = Pipeline([
    ('scaler', StandardScaler()),
    ('select', SelectKBest(k=100)),  # Done per fold
    ('clf', RandomForestClassifier())
])
scores = cross_val_score(pipe, X, y, cv=cv, scoring='roc_auc')
```

### Optional SW-F1 sensitivity analysis

When near-duplicates may remain within the test set, use SW-F1 alongside conventional F1. Patient-level grouping and train-test overlap checks remain essential.

1. Prespecify and document the input representation, similarity function, and parameters for all models. For example, use a Gaussian kernel with a stated bandwidth on features standardized using training data.
2. Within each test fold, weight observation `i` by `w_i = 1 / sum_j k(x_i, x_j)` over all test inputs, including itself. Use similarities in `[0, 1]` with `k(x_i, x_i) = 1`. Sum weights for TP, FP, and FN to compute SW-F1.
3. Compare F1 and SW-F1 on identical predictions. Report the raw count `n`, total weight `sum(w)`, and effective sample size `n_eff = sum(w)^2 / sum(w^2)`. Retain one observation per duplicate group using a documented rule shared across models, recompute weights and both scores, and report any changes in model rankings.

## Related Skills

- machine-learning/omics-classifiers - Model training
- experimental-design/multiple-testing - Multiple hypothesis correction
- machine-learning/biomarker-discovery - Feature selection within CV


<!-- AUTHOR_SIGNATURE: 9a7f3c2e-MD-BABU-MIA-2026-MSSM-SECURE -->

## References

- [Numeric versus embedding pipelines for optimized clinical risk prediction. JAMIA Open (2026).](https://pubmed.ncbi.nlm.nih.gov/42921350/)
- [Safety and accuracy diverge across deployment conditions in clinical large language models. npj Digital Medicine (2026).](https://pubmed.ncbi.nlm.nih.gov/43104005/)
- [A novel method for analyzing output variations from large language model caused by different input option orders and improving applications of large language models in medicine. JAMIA Open (2026).](https://pubmed.ncbi.nlm.nih.gov/43142108/)
- [Similarity Weighted F1: How Similarity between Objects Affects Model Evaluation. arXiv (2026).](http://arxiv.org/abs/2612.26974v1)
