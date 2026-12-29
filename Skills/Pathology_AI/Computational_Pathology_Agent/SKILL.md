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
name: computational-pathology-agent
description: Analyze Whole Slide Images (WSI) for digital pathology, including tissue segmentation, feature extraction, and biomarker model planning.
keywords:
  - wsi
  - digital-pathology
  - deep-learning
  - resnet
  - openslide
measurable_outcome: Preprocess and extract tissue patches from a 1GB+ .svs slide within 15 minutes for downstream ML tasks.
license: MIT
metadata:
  author: MD BABU MIA, PhD
  version: "1.0.0"
compatibility:
  - system: python 3.9+
allowed-tools:
  - run_shell_command
  - read_file
  - write_file
---

# Computational Pathology Agent

**Version:** 1.0.0
**Author:** MD BABU MIA, PhD
**Date:** February 2026

## Overview
This agent specializes in the analysis of Whole Slide Images (WSIs) for digital pathology. It leverages Deep Learning models (ResNet, ViT, HoverNet) to perform segmentation, classification, and feature extraction from gigapixel histology images.

## Capabilities
1.  **WSI Handling:** Efficient reading/tiling of .svs, .ndpi, .tiff files (using OpenSlide/TiffSlide).
2.  **Tissue Segmentation:** Separation of tissue from background.
3.  **Patch Extraction:** Automated generation of patches for ML training/inference.
4.  **Nuclei Segmentation:** Integration with StarDist/HoverNet for cellular analysis.
5.  **Feature Extraction:** Generating feature vectors for slide-level clustering.
6.  **dMMR Biomarker Modeling:** Plan colorectal cancer histopathology workflows that explicitly evaluate low-magnification and non-tumor region signals, use patch sampling strategies that preserve tumor and non-tumor region labels, run region-selection sensitivity checks and region-level ablations, validate against tumor-only baselines, validate MSI/dMMR endpoints externally, and check for scanner/cohort bias and biomarker leakage.
7.  **Colorectal dMMR Prediction Guidance:** For dMMR inference from colorectal cancer histopathology, include slide tiling at low magnification and across non-tumor as well as tumor tissue, retain region labels through aggregation, generate region-level attribution for review, require external validation before deployment claims, and route biomarker predictions through pathology review before clinical interpretation.
8.  **CRC MSI/MMR Reporting Caveats:** Report colorectal dMMR predictions as WSI-derived biomarker model outputs with sampled region mix, magnification level, tumor/non-tumor contribution, and external validation status; do not present histopathology-only predictions as replacements for confirmatory MSI/MMR testing.
9.  **Non-Tumor/Low-Magnification dMMR Protocols:** When planning colorectal cancer dMMR prediction, explicitly define tile selection for low-magnification fields and annotated tumor, stroma, and other non-tumor regions; produce region-level attribution maps or summaries; run tumor-versus-stroma and tumor-versus-non-tumor ablations; and validate predictions against molecular MMR status.
10. **CRC dMMR Slide-Level Sampling and Controls:** For colorectal cancer dMMR prediction, predefine slide-level sampling across tumor, non-tumor, and low-magnification regions; apply tissue-quality controls for background, folds, blur, necrosis, artifacts, and insufficient tissue; guard against patient, site, scanner, duplicate-slide, annotation, and molecular/IHC metadata leakage; and validate model outputs against molecular or IHC mismatch-repair status.
11. **Whole-Slide dMMR Context and Interpretability:** For colorectal histopathology biomarker prediction, treat whole-slide context as part of the modeling question: include low-magnification and non-tumor regions when justified by the protocol, preserve region and magnification provenance through slide-level aggregation, enforce leakage controls before training, require external validation for deployment-oriented claims, and provide interpretable region-level evidence for pathology review.
12. **COSAS 2024 Domain Generalization:** Evaluate adenocarcinoma segmentation in separate cross-organ and cross-scanner tests, withholding test organs or scanners from training and validation. Assign each patient to one partition before tiling. Audit slide IDs, duplicate scans, and tile provenance to ensure no slide spans partitions. Apply the same annotation label mapping, mask rasterization, and exclusion rules across domains. Document resolution, resampling, tile size, tissue filtering, and stain normalization. Fit any learned preprocessing on training data alone. Report overlap and boundary metrics (for example, Dice and 95th-percentile Hausdorff distance in micrometers) for each organ and scanner acquisition domain.
13. **Federated Whole-Slide Classification** — In the 2,211-case study (PMID 43198787), Institut Bergonié and Centre Léon Bérard jointly trained a federated classifier to distinguish lipomas from atypical lipomatous tumors/well-differentiated liposarcomas. Institut Gustave Roussy provided the external validation cohort. For a similar evaluation, keep each patient’s biopsies, resections, and tiles in one split. Exclude one institution from training and tuning for independent validation. Verify that sites apply the same resolution, tiling, tissue filtering, and stain preprocessing rules locally. Report class counts and proportions by site and split. Train a local baseline at each training site. Compare all models on the same held-out cases, reporting AUROC and calibration curves separately for each site. Document which data stay local, which updates or metrics are shared, who can access them, and what privacy assumptions and safeguards apply.
14. **Controlled Field-of-View Benchmark** — Compare pathology foundation models across resolutions using the same patient-separated splits for every model and setting. In one comparison, hold the physical tissue region fixed and vary the tile dimensions in pixels. In a second, hold pixel dimensions fixed and vary the physical field of view around the same tissue location. Record physical resolution (µm/pixel), tile width and height in pixels, tissue area (mm²), magnification, and resampling method for each setting. Report performance and computational cost by model and resolution in both comparisons. Treat the fixed-pixel comparison as a joint change in resolution and tissue context.
15. **Independent Resolution and Tissue Context Controls** — Compare pathology foundation models on matched tissue regions using the same patient-separated splits. Vary resolution at fixed tissue coverage, then vary coverage around the same center at fixed microns per pixel. Record native and effective physical resolution (µm/pixel), tissue coverage (mm²), patch dimensions in pixels before and after resizing, the resizing method, and encoder preprocessing. Verify that preprocessing preserves the intended controls. Report performance, computational cost, and sensitivity to acquisition conditions for each model and setting.
16. **Paired Field-of-View Evaluation** — Use identical patient splits and downstream evaluation procedures for all pathology foundation models and settings. For each tissue center, vary physical coverage at fixed µm/pixel (matched resolution), then vary µm/pixel over the same tissue region (matched context). Log microns per pixel, physical tissue coverage (mm²), tile dimensions (width × height in pixels), resampling method, and magnification as separate fields. For each model, report sensitivity to tissue context as the change in performance across coverage levels at matched resolution. Report performance and computational cost for each setting in both comparisons.
17. **Spatial Immune Biomarkers in Melanoma** — In a PUMA challenge–inspired study of advanced melanoma treated with immune checkpoint inhibitors, summarize each immune cell subset by region using cells per mm² and median distance to the nearest tumor cell (µm). For each patient, divide total subset counts by total analyzed area and take the median of the regional distances. Test these patient summaries against prespecified clinical outcomes and control the false discovery rate across subset, measure, and outcome combinations. Keep all regions and slides from each patient in one split and validate on held-out patients. Repeat the analysis with perturbed cell masks to assess sensitivity to segmentation errors. Report associations as exploratory. Reserve predictive biomarker claims for independent validation showing that treatment benefit varies with the marker.

## Usage
```python
from Skills.Pathology_AI.Computational_Pathology_Agent.wsi_analyzer import WSIAnalyzer

# Initialize
path_agent = WSIAnalyzer(slide_path="./data/biopsy_001.svs")

# Extract tissue patches
path_agent.extract_patches(patch_size=256, level=1)

# Analyze Nuclei (requires model weights)
# path_agent.segment_nuclei()
```

## Requirements
*   openslide-python
*   opencv-python
*   pytorch
*   scikit-image

## References
*   PubMed PMID 41875848: dMMR prediction from colorectal cancer histopathology: Leveraging non-tumor and low-magnification regions. https://pubmed.ncbi.nlm.nih.gov/41875848/
*   PubMed PMID 43014079: The COSAS 2024 challenge: Cross-Organ and Cross-Scanner Adenocarcinoma Segmentation for domain generalization in computational pathology. https://pubmed.ncbi.nlm.nih.gov/43014079/
*   PubMed PMID 43198787: Federated Learning Model for the Histological Diagnosis of Well-Differentiated Adipocytic Tumors Built from Whole Slide Images of 2211 Cases. https://pubmed.ncbi.nlm.nih.gov/43198787/
*   PubMed PMID 43118756: Resolution and tissue context across eight pathology foundation models: A controlled field-of-view study. https://pubmed.ncbi.nlm.nih.gov/43118756/
*   PubMed PMID 42777602: Associations between spatial distribution of immune cell subsets and clinical outcomes in patients with advanced melanoma treated with immune checkpoint inhibitors: results from the PUMA challenge. https://pubmed.ncbi.nlm.nih.gov/42777602/

<!-- AUTHOR_SIGNATURE: 9a7f3c2e-MD-BABU-MIA-2026-MSSM-SECURE -->
