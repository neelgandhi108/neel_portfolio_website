---
title: "Next-Generation Sequencing and Genomic Data Classification"
excerpt: "Stacked ensemble model on ClinVar genomic data outperforming baseline ML models by 3–5%, paired with LIME, SHAP, permutation importance, and PDP interpretability."
collection: portfolio
thumbnail: /images/projects/GeneticVariant.jpg
github: "https://github.com/neelgandhi108/Genetic-Variant-Classifications"
tech:
  - Machine Learning
  - Bioinformatics
  - Explainable AI (SHAP/LIME)
---

<div class="detail-figure">
  <img src=\"{{ '/images/projects/GeneticVariant.jpg' | relative_url }}\" alt="Genomic Variant Classification">
</div>

### Overview

Built a stacked ensemble learning pipeline for classifying genetic variants on **ClinVar** next-generation sequencing data, improving classification accuracy by **3–5%** over existing ML baselines.

### Key Contributions

- Engineered a stacked ensemble classifier tailored to imbalanced genomic variant annotations.
- Conducted global and local interpretability analyses using **SHAP**, **LIME**, **permutation feature importance**, and **Partial Dependence Plots (PDP)** to identify the most influential biological features.
