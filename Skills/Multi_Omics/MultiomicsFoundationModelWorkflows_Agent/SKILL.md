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
name: 'multiomics-foundation-model-workflows'
description: 'Select and evaluate BulkRNABert, MOJO or CellScribe for cancer and single-cell research by checking assay compatibility, checkpoint terms, inference and performance across cohorts.'
measurable_outcome: 'Execute skill workflow successfully with valid output within 15 minutes.'
allowed-tools:
  - read_file
  - run_shell_command
  - web_fetch
---

# Multiomics Foundation Model Selection and Evaluation

## Overview

Match a research question and its available assays to a checkpoint, then verify that the data, usage rights and compute environment support inference. Separate a successful example run from evidence that a model improves on conventional methods in independent patients.

## When to Use This Skill

- Choose a representation for cancer classification or survival analysis from bulk RNA-seq, DNA methylation or both.
- Assess whether raw single-cell RNA-seq counts support cell typing or malignant cell state profiling.
- Reproduce an upstream example, investigate feature mismatches or plan a comparison across cohorts.

## Core Capabilities

1. **Select a model.** Define the endpoint, prediction time, unit of analysis and modalities available at prediction time. Use the table to justify the choice or flag an unsupported task.
2. **Verify access and compute.** Check the actual files, applicable licenses and runtime before loading weights.
3. **Validate inputs.** Reconcile specimens, identifiers, feature order and units against the selected checkpoint.
4. **Test inference.** Run the smallest relevant example and check the output before processing a cohort.
5. **Evaluate generalization.** Compare with conventional baselines on identical splits and report limitations by model and cohort.

### Model selection and limitations

| Research question and available data | Model and output | Limitation to report |
|---|---|---|
| Can bulk RNA-seq inform cancer type or survival? | **BulkRNABert** produces a sample embedding for a classifier or survival model. | A fixed gene panel limits transfer across assays. A TCGA-pretrained variant may already have seen the evaluation patients. |
| Does paired methylation add information to bulk RNA-seq? | **MOJO** produces a joint embedding for a matched specimen. | Averaging methylation by gene loses site resolution. Restricting analysis to paired cases can introduce selection bias. |
| Can a sample with only methylation or only RNA be encoded in the joint space? | Use **MOJO-Extended-Pretraining** with the absent modality masked. Compare RNA-only cases with BulkRNABert when compatible. | Missingness may identify the study site. Report each modality pattern separately. |
| What is the cell type or which malignant programs are active? | **CellScribe** generates type labels or program scores and a dominant hallmark from single-cell counts. | Generated labels can be unsupported or ambiguous. The state task reflects malignant programs from 3CA and needs separate validation in other contexts. |

If no row fits, name the missing assay or unsupported endpoint. Bulk embeddings require a separately fitted or validated task head before reporting predictions. Treat all outputs as research results.

### Checkpoints, rights and runtime

Use the repository implementation at [revision `47fbabf`](https://github.com/instadeepai/multiomics-open-research/tree/47fbabf45061475b81f034398ddaf3f391c652f4) for the examples. For another revision, recheck the loader signatures, feature lists and `setup.py`.

- **BulkRNABert** reads `checkpoints/<model_name>/config.json` and `params.joblib` locally. Choose among `bulk_rna_bert_tcga`, `bulk_rna_bert_gtex_encode` and `bulk_rna_bert_gtex_encode_tcga` with pretraining overlap in mind.
- **MOJO** retrieves `config.json` and `params.joblib` from `InstaDeepAI/MOJO` under `jax_params/` or `extended_pretraining/jax_params/`.
- **CellScribe** uses the `InstaDeepAI/CellScribe` snapshot. Verify `model.safetensors`, configuration, tokenizer, `gene_list.txt` and `cell_types.txt` together.

Record the source URL, resolved revision, file hashes, access status, intended use and terms for each artifact. Verify actual weights, including any Git LFS objects, before loading. Load Joblib files only from a trusted source. The Hub helpers can follow a moving default branch. Retain the resolved snapshot IDs and verify hashes on replay.

Check the repository and model cards for Apache-2.0 terms. **CellScribe's bundled scFoundation encoder weights are restricted to noncommercial research** under their separate license. Check the checkpoint notice and the applicable TCGA, CELLxGENE, 3CA or local data terms independently. If access, provenance or permission is unresolved, withhold that run and identify the blocker. Keep patient data local.

Use an isolated environment with the pinned checkout installed via `python -m pip install -e .` from its root. The referenced package specifies Python ≥3.10, JAX and jaxlib 0.4.19 with Haiku 0.0.10 for the bulk examples, and PyTorch ≥2.6 with Transformers ≥4.51 excluding 5.3.0 for CellScribe. Record resolved versions, CPU or accelerator model, backend, driver and CUDA versions if relevant, available RAM and device memory, precision, batch size and seed. Check `jax.devices()` or `torch.cuda.is_available()` before choosing the device. Start with one sample and measure peak memory before scaling up.

### Input checks

Keep a separate table of pseudonymous patient or donor, specimen, cell, collection time, site, cohort and outcome keys. Verify unique observation IDs, orient rows as observations and exclude all metadata from features. Check the original header for duplicates before a CSV reader renames them. Record the mapping version and counts of matched, duplicated, missing and discarded features. Reject unresolved collisions, nonfinite values and unexplained unit changes.

- **BulkRNABert** expects nonnegative expression in the checkpoint's gene order. For the TCGA example, use unlogged TPM (`tpm_unstranded` in the GDC preprocessing script) and compare versionless Ensembl IDs with `data/bulkrnabert/common_gene_id.txt`. Resolve any collisions after stripping version suffixes. Require the ordered list and `config.n_genes` to agree.
- **MOJO** requires one-to-one alignment by specimen and time point. Audit unmatched rows before reordering. Match both matrices to the ordered gene symbols in the two `data/mojo/` sample headers after excluding metadata. Use TPM and per-gene mean beta values in [0, 1] based on the documented 450K probe annotations. If only probe IDs are available, verify the annotation and aggregation before proceeding.
- **Both bulk paths** require a complete ordered panel for each observed modality. Stop on missing required features. Apply `preprocess_omic` once and let the matching tokenizer perform binning. For a whole absent MOJO modality, load with `extended_pretraining=True` and pass `[None] * batch_size` to that modality's tokenizer with fixed-length padding.
- **CellScribe** takes nonnegative integer UMI counts with HGNC symbols. Select the raw count layer, exclude empty cells and check that each cell retains counts after mapping. The predictor maps to 19,264 genes, drops extra genes, fills absent genes with zeros and applies CP10k and log1p internally. Report coverage and investigate poor overlap before interpreting labels.

### Reproducible inference checks

Run the selected Python block from the root of the pinned, installed repository after the checks above. The examples use bundled data. MOJO and CellScribe may download weights on first use. Log the sample file hash, device, seed, output shape or parsed result and elapsed time.

**BulkRNABert** — pool the fourth layer over genes.

```python
from pathlib import Path
import haiku as hk
import jax
import jax.numpy as jnp
import pandas as pd
from multiomics_open_research.bulk_rna_bert.pretrained import get_bulkrnabert_pretrained_model
from multiomics_open_research.common.preprocess import preprocess_omic

root = Path("data/bulkrnabert")
genes = (root / "common_gene_id.txt").read_text().splitlines()
row = pd.read_csv(root / "tcga_sample.csv", nrows=1)
params, forward, tok, cfg = get_bulkrnabert_pretrained_model(
    "bulk_rna_bert_tcga", embeddings_layers_to_save=(4,)
)
assert len(genes) == len(set(genes)) == cfg.n_genes
x = preprocess_omic(row.loc[:, genes], cfg)
ids = jnp.asarray(tok.batch_tokenize(x), dtype=jnp.int32)
out = hk.transform(forward).apply(params, jax.random.PRNGKey(0), ids)
z = out["embeddings_4"].mean(axis=1)
assert z.shape == (1, cfg.embed_dim) and jnp.isfinite(z).all()
print(z.shape)
```

**MOJO** — verify the first pair before pooling the joint representation.

```python
import haiku as hk
import jax
import jax.numpy as jnp
import pandas as pd
from multiomics_open_research.common.preprocess import preprocess_omic
from multiomics_open_research.mojo.pretrained import get_mojo_pretrained_model

frames = {
    k: pd.read_csv(f"data/mojo/tcga_{k}_sample.csv", index_col="identifier", nrows=1)
         .drop(columns="cohort")
    for k in ("rnaseq", "methylation")
}
rna, meth = frames["rnaseq"], frames["methylation"]
assert rna.index.equals(meth.index) and rna.columns.equals(meth.columns)
params, forward, toks, cfg = get_mojo_pretrained_model()
assert rna.shape == (1, cfg.sequence_length)
ids = {}
for k, frame in frames.items():
    values = preprocess_omic(frame, cfg, k)
    tokens = toks[k].batch_tokenize(values, pad_to_fixed_length=True)
    ids[k] = jnp.asarray(tokens, dtype=jnp.int32)
out = hk.transform(forward).apply(params, jax.random.PRNGKey(0), ids)
z = out["after_transformer_embedding"].mean(axis=1)
assert z.shape == (1, cfg.embed_dim) and jnp.isfinite(z).all()
print(z.shape)
```

**CellScribe** — check one cell type prediction using the high-level predictor.

```python
import pandas as pd
import torch
from multiomics_open_research.cellscribe.pretrained import get_cellscribe_predictor

torch.manual_seed(0)
cells = pd.read_csv("data/cellscribe/cell_typing_sample.csv", index_col=0, nrows=1)
device = "cuda" if torch.cuda.is_available() else "cpu"
predictor = get_cellscribe_predictor(device=device)
labels = predictor.predict_cell_type(cells.to_numpy(), cells.columns.tolist())
assert len(labels) == 1 and labels[0] and labels[0].strip()
print(labels[0])
```

For state inference, use `cell_state_sample.csv` with `predict_cell_state`. Inspect each result's `programs` and `hallmark`. Flag unparsed or out-of-vocabulary responses and retain them in the evaluation denominator.

### Patient-level and cross-cohort evaluation

1. **Lock the design.** Define eligible observations, label vocabulary, prediction time, primary metric and aggregation rule for repeated samples. For survival, specify time origin, units, event coding and censoring. Exclude information collected after prediction time.
2. **Separate people first.** Reserve an independent study or site for external testing. Split the remaining patients into training, validation and test groups with a recorded seed. Keep all visits, aliquots, paired assays and cells from each person together. Assert disjoint patient sets across all partitions. If linkage is unavailable, report that independence cannot be verified. Check for overlap with pretraining and annotation sources separately, including TCGA for bulk models and CELLxGENE or 3CA for CellScribe. Mark unknown overlap explicitly.
3. **Fit fairly.** Learn imputation, scaling, feature selection, projection and task heads on training data only. Use training donors for prompt examples. Choose hyperparameters and thresholds on validation data. Use the same eligible observations, splits and endpoint definitions for each comparison.

| Endpoint | Conventional comparison | Report |
|---|---|---|
| Cancer type | Regularized logistic regression on log-transformed TPM. For MOJO, compare RNA alone, methylation alone and concatenated features on the same paired cases. | Macro F1, class support and confusion matrix |
| Time to event | Penalized Cox regression on available clinical covariates and a separate model with assay features | Concordance index, event counts and censoring fraction |
| Cell type | Nearest centroid on normalized expression using training donors | Macro F1 over a fixed ontology mapping, donor counts and unresolved label rate |
| Cell state | Direct gene-set scoring with prespecified program signatures | Rank correlation against independent reference scores and hallmark agreement where available |

Freeze the full pipeline and evaluate once per held-out cohort. Report internal and external results separately, including model–baseline differences, patient- or donor-level bootstrap intervals, feature coverage and shifts in assay platform, case mix or missingness. Distinguish agreement with a score used to construct labels from independent validation. If a cohort defines the cancer label, holding it out tests unseen classes. Use an independent study with overlapping labels for a closed-set comparison. With only one study, mark external validation as pending.

## Inputs / Outputs

**Inputs**

- Research endpoint, intended use, available assays, units, feature annotations and pseudonymous linkage table.
- Cohort and outcome definitions, permitted data sources, checkpoint locations and compute constraints.

**Outputs**

- A model decision with rejected alternatives, per-model limitations, access and license findings, and the input audit.
- A run record with code and weight revisions, environment, feature order, preprocessing, seed, example results or a specific reason inference was skipped.
- A split manifest and comparison table by cohort with baselines, sample counts, uncertainty and remaining validation gaps. Mark unmeasured results as pending.

Within 15 minutes, return the selection and readiness report plus any completed inference checks. If downloads, hardware or absent labels prevent evaluation, state what remains and the next required check. Never infer performance from the example files.

## References

- [Multiomics Open Research repository](https://github.com/instadeepai/multiomics-open-research) and [package requirements](https://github.com/instadeepai/multiomics-open-research/blob/47fbabf45061475b81f034398ddaf3f391c652f4/setup.py)
- [BulkRNABert model card](https://huggingface.co/InstaDeepAI/BulkRNABert) and [TCGA preprocessing script](https://github.com/instadeepai/multiomics-open-research/blob/47fbabf45061475b81f034398ddaf3f391c652f4/scripts/preprocess_tcga_rna_seq.py)
- [MOJO model card](https://huggingface.co/InstaDeepAI/MOJO) and [RNA-seq and methylation alignment methods](https://openreview.net/pdf/575da5da120be8835408a21d1c810cbfcf981121.pdf)
- [CellScribe model card and notices](https://huggingface.co/InstaDeepAI/CellScribe) and [scFoundation Model License](https://github.com/biomap-research/scFoundation/blob/main/MODEL_LICENSE)
