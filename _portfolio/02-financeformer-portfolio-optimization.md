---
title: "FinanceFormer: Transformer-based Model for Investment Portfolio Optimization"
excerpt: "PyTorch Transformer architecture without positional embeddings for cross-sectional return ranking across 300 stocks, achieving a 0.85 Pearson correlation coefficient."
collection: portfolio
thumbnail: /images/projects/FinanceFormer.jpg
github: "https://github.com/neelgandhi108/FinanceFormer"
tech:
  - PyTorch
  - Transformers
  - Quantitative Finance
---

<div class="detail-figure">
  <img src=\"{{ '/images/projects/FinanceFormer.jpg' | relative_url }}\" alt="FinanceFormer Portfolio Optimization">
</div>

### Overview

Developed **FinanceFormer**, a PyTorch Transformer architecture tailored for cross-sectional return ranking and large-scale investment portfolio optimization across multi-feature equity universes.

### Key Contributions

- Designed a position-embedding-free Transformer encoder suited to permutation-invariant cross-asset ranking across **300 stocks**.
- Achieved a **Pearson correlation coefficient of 0.85** on relative return ranking across investment targets.
