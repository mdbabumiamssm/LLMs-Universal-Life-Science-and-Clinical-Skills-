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
name: 'multimodal-radpath-fusion-agent'
description: 'AI-powered multimodal diagnostic fusion integrating radiology imaging (CT/MRI/PET), digital pathology (WSI), genomics, and clinical data for comprehensive cancer diagnosis and treatment planning.'
measurable_outcome: Execute skill workflow successfully with valid output within 15 minutes.
allowed-tools:
  - read_file
  - run_shell_command
---


# Multimodal Radiology-Pathology Fusion Agent

The **Multimodal Radpath Fusion Agent** integrates diverse clinical data sources including radiology imaging (CT, MRI, PET), digital pathology whole slide images, genomic profiling, and electronic health records using state-of-the-art multimodal deep learning for comprehensive cancer diagnosis, treatment response prediction, and prognostic modeling.

## When to Use This Skill

* When integrating radiology and pathology for unified tumor assessment.
* For treatment response prediction using multimodal imaging.
* To predict molecular features from imaging (imaging genomics).
* When building comprehensive prognostic models.
* For tumor board decision support with AI second opinion.

## Core Capabilities

1. **Radiology-Pathology Fusion**: Integrate macro and microscopic views.

2. **Imaging-Genomics Correlation**: Predict molecular features from imaging.

3. **Treatment Response Prediction**: Multi-modal response modeling.

4. **Survival Prediction**: Comprehensive prognostic models.

5. **Tumor Characterization**: Integrate phenotype from all modalities.

6. **Clinical Decision Support**: AI-assisted tumor board recommendations.

7. **Dermatology and Dermoscopic Image Triage**: Evaluate clinical and dermoscopic images for basal cell carcinoma and common mimickers as multimodal LLM decision support, with explicit image-quality constraints, differential diagnosis limits, and clinician-overread safeguards.

8. **Conflict-Aware Breast Cancer Decision Support (BreastAID)**: Use BreastAID as a reported feasibility example for discordant or incomplete imaging, pathology, and clinical evidence. The available abstract describes modality-specific perception, a central evidence memory, symbolic guideline constraints, and constrained LLM-assisted arbitration producing structured conflict explanations and evidence summaries to support auditability. The exact conflict representation and conclusion-audit procedure were not verified from full text or a matching implementation; do not infer an evidence schema or reproducible audit protocol. Evaluation used a synthetic reasoning benchmark aligning evidence across patients (conflict-case accuracy 0.921, unsupported reasoning error rate 0.100, conflict-detection F1 0.904) and three retrospective institutional cohorts (diagnostic accuracies 93.2%, 95.3%, 89.4%), with conventional fusion and structured-evidence LLM comparators. Treat these as feasibility and reasoning-reliability findings, requiring prospective patient-level multimodal and clinical-workflow validation before deployment. See the BreastAID reference and abstract mirror below.

9. **Auditable Evidence Reconciliation** — Apply the BreastAID case study to document agreement, contradictions, and evidence gaps before fusion using the local workflow below.

10. **Breast Cancer Conflict Assessment** — For breast cancer research cases, use the BreastAID-inspired evidence table to record each imaging, pathology, and molecular finding with its provenance. Flag discordant findings and carry unresolved conflicts into the final report.

11. **Multimodal Conflict Evaluation** — Use the BreastAID-inspired evaluation under Quality Control to test fusion with missing or discordant evidence, compare it with unimodal baselines, and generate an auditable conflict report for each run.

12. **BreastAID-Inspired Conflict Review** — Test breast cancer research cases in which imaging, pathology, or clinical observations disagree. Record each modality separately and distinguish missing inputs from those withheld for ablation. Withhold one modality at a time and trace each synthesized conclusion to its supporting and conflicting row IDs before and after each ablation. Refer every unresolved conflict to the relevant specialist and record the outcome or pending status.

## Supported Modalities

| Modality | Data Type | Features Extracted |
|----------|-----------|-------------------|
| CT | DICOM volumes | Radiomics, deep features |
| MRI | Multi-sequence DICOM | Texture, perfusion, ADC |
| PET | SUV maps | Metabolic features |
| H&E WSI | SVS/NDPI images | Histology, spatial patterns |
| IHC | Stained slides | Biomarker quantification |
| WES/WGS | VCF | Mutations, TMB, signatures |
| RNA-seq | Expression matrix | Pathway signatures |
| Clinical | EHR data | Demographics, labs, history |

## Fusion Architectures

| Architecture | Method | Best For |
|--------------|--------|----------|
| AMRI-Net | Attention fusion | Radiology focus |
| PathOmCLIP | Contrastive learning | Path-omics alignment |
| SMuRF | Swin Transformer | Multi-region integration |
| MultiModal Transformer | Self-attention | All modalities |
| GNN Fusion | Graph networks | Spatial relationships |

## Workflow

1. **Data Ingestion**: Collect radiology, pathology, genomics, clinical.

2. **Preprocessing**: Standardize each modality.

3. **Feature Extraction**: Extract modality-specific features.

4. **Alignment**: Temporal and spatial alignment of data.

5. **Fusion**: Multi-modal deep learning integration.

6. **Prediction**: Diagnosis, response, survival prediction.

7. **Output**: Integrated report with explanations.

### Evidence reconciliation before fusion

Use this local reporting template for the BreastAID case study. Assign each finding a row ID and record the lesion and assessment date.

| Row ID | Modality | Availability | Finding or gap | Source location |
|--------|----------|--------------|----------------|-----------------|
| R1 | Radiology | Present / missing / unusable | Imaging assessment | Study ID and series or report section |
| P1 | Pathology | Present / missing / unusable | Tissue diagnosis | Specimen ID and slide or report section |
| G1 | Genomics | Present / missing / unusable | Assay result | Sample ID and assay report |
| C1 | Clinical | Present / missing / unusable | History or examination | Dated note and section |

* Compare findings addressing the same question, lesion, and time point. Flag incompatible conclusions as discordant and cite both row IDs. Classify agreement as concordant. If fewer than two modalities are comparable, mark agreement as indeterminate.
* Record missing or unusable evidence as unknown, never as a negative finding. Link each conclusion to supporting and conflicting rows and explain how each conflict was resolved or why it remains open.
* Abstain from the affected conclusion if essential evidence is unavailable, source alignment is uncertain, or an unresolved contradiction could change the decision. Send the table and specific question to the relevant radiologist, pathologist, or multidisciplinary tumor board for review.

* For each unresolved conflict, include both findings, their source row IDs, the affected conclusion, and the reason it remains open in the final report. Record whether specialist review was requested and the question for the reviewer.

## Example Usage

**User**: "Integrate this lung cancer patient's CT scan, biopsy pathology, and genomic profiling for comprehensive assessment and treatment recommendation."

**Agent Action**:
```bash
python3 Skills/Clinical/Multimodal_Radpath_Fusion_Agent/multimodal_fusion.py \
    --ct_dicom ct_chest/ \
    --pet_dicom pet_scan/ \
    --wsi_path biopsy.svs \
    --genomic_vcf tumor_wes.vcf \
    --rna_expression expression.tsv \
    --clinical_ehr patient_data.json \
    --task treatment_recommendation \
    --cancer_type nsclc \
    --output integrated_assessment/
```

## Output Components

| Output | Description | Format |
|--------|-------------|--------|
| Integrated Diagnosis | Multi-modal classification | .json |
| Treatment Prediction | Response probabilities | .json |
| Survival Estimate | Prognostic curves | .json, .png |
| Feature Attribution | Modality importance | .json |
| Attention Maps | Visual explanations | .npy, .png |
| Clinical Report | Summary for tumor board | .pdf |
| Confidence Scores | Prediction uncertainty | .json |

## Clinical Applications

| Application | Modalities | Performance |
|-------------|------------|-------------|
| NSCLC IO Response | CT + H&E + PD-L1 | AUC 0.85 |
| HCC Treatment Selection | MRI + H&E + AFP | AUC 0.82 |
| Breast Neoadjuvant | MRI + H&E + HER2 | AUC 0.88 |
| HNSCC HPV/Prognosis | CT + H&E + p16 | AUC 0.89 |
| GBM Survival | MRI + H&E + MGMT | C-index 0.76 |

## Imaging-Genomics Predictions

| Molecular Feature | Imaging Modality | Accuracy |
|-------------------|------------------|----------|
| EGFR mutation | CT | 75-80% |
| KRAS mutation | CT | 70-75% |
| PD-L1 expression | CT + H&E | 80-85% |
| MSI status | H&E | 85-90% |
| TMB level | H&E | 75-80% |
| HRD status | H&E | 78-83% |

## AI/ML Components

**Feature Extraction**:
- 3D ResNet for CT/MRI volumes
- Vision Transformers for WSI
- Foundation models (CONCH, UNI)

**Fusion Methods**:
- Cross-attention mechanisms
- Multimodal transformers
- Contrastive multimodal learning

**Prediction Models**:
- Multi-task learning
- Survival analysis (DeepSurv)
- Uncertainty quantification

## Prerequisites

* Python 3.10+
* PyTorch, transformers
* SimpleITK, OpenSlide
* Foundation model weights
* GPU with 32GB+ VRAM (recommended)

## Related Skills

* Radiomics_Pathomics_Fusion_Agent - Imaging-specific fusion
* Pathology_AI/CONCH_Agent - Pathology foundation model
* Pan_Cancer_MultiOmics_Agent - Genomic integration
* Virtual_Lab_Agent - AI research coordination

## Integration with Clinical Workflow

| Integration Point | System | Purpose |
|-------------------|--------|---------|
| PACS | Radiology archive | Image retrieval |
| LIS | Pathology system | Slide access |
| EHR | Medical records | Clinical data |
| Tumor Board | MDT platform | Decision support |
| Reporting | Clinical reports | Documentation |

## Special Considerations

1. **Data Alignment**: Ensure temporal correspondence
2. **Missing Modalities**: Handle incomplete multimodal data
3. **Privacy**: HIPAA compliance for clinical integration
4. **Validation**: Multi-site validation essential
5. **Explainability**: Clinical trust requires interpretability

## Explainability Methods

| Method | Output | Purpose |
|--------|--------|---------|
| Attention Maps | Heatmaps | Important regions |
| SHAP Values | Feature importance | Modality contribution |
| GradCAM | Activation maps | Visual explanation |
| Counterfactuals | What-if analysis | Decision boundaries |

## Quality Control

| QC Check | Threshold | Action |
|----------|-----------|--------|
| Image Quality | Score >0.7 | Flag for review |
| Data Completeness | >80% fields | Proceed or wait |
| Prediction Confidence | >0.6 | Report with confidence |
| Calibration | ECE <0.1 | Trust probabilities |

### BreastAID-inspired conflict evaluation

Before fusion, record each modality’s findings and provenance in the evidence table above. Have specialists identify contradictory row pairs and the affected decisions independently of the model.

Evaluate concordant and discordant cases separately using their pre-fusion classifications. For each group, report case counts, accuracy against an expert reference among answered cases, and the fraction of all cases in which the agent abstained. Report indeterminate cases separately.

For held-out breast cancer research cases, evaluate the following against specialist review of the same available evidence.

* **Missing-modality robustness** — Withhold one modality at a time and report changes in accuracy, abstentions, and conflict detection relative to complete cases.
* **Discordant inputs** — Run cases with specialist-confirmed contradictions. Check whether the model flags both rows and the affected decision. Withhold one side of each pair in turn and check that the model distinguishes missing evidence from agreement.
* **Unimodal baselines** — Run each available modality alone on the same cases and decision question. Compare accuracy among answered cases and abstention rates with fusion using the same reference and original case groups.
* **Consistency** — Repeat each assessment with the same evidence in a different order and compare conflict labels, conclusions, and referral decisions.
* **Auditability** — Check that reviewers can trace conclusions and conflicts to the original sources and that every unresolved conflict remains visible in the report.
* **Specialist referral** — Count missed and unnecessary referrals against specialist judgments and check that each referral identifies the relevant evidence and review question.
* **Conflict report** — Attach the evidence table for each run, mark withheld rows, and link each conflicting pair to the affected conclusion and resolution or reason for abstention. Apply the abstention criteria above even if confidence is high. Require the relevant specialist or tumor board to review abstained conclusions before release. Record the review question and outcome, marking pending reviews explicitly.

## Author

MD BABU MIA

## References

- https://pubmed.ncbi.nlm.nih.gov/41952838/
- BreastAID: an auditable conflict-aware multimodal reasoning framework for breast cancer decision support. https://pubmed.ncbi.nlm.nih.gov/43110578/ — Abstract accessed through [JoVE's mirror](https://visualize.jove.com/43110578-breastaid-an-auditable-conflict-aware-multimodal-reasoning-framework-for-breast-cancer-decision-support); full text and a matching implementation were not verified.

<!-- AUTHOR_SIGNATURE: 9a7f3c2e-MD-BABU-MIA-2026-MSSM-SECURE -->
