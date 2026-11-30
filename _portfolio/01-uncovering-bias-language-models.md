---
title: "Uncovering Bias in Language Models: An Investigation into Stereotypical Text Generation"
excerpt: "Evaluated gender, profession, race, and religion stereotypes on StereoSet and mitigated bias across T5, GPT, BERT, and BART using MEND and multi-teacher knowledge distillation."
collection: portfolio
thumbnail: /images/projects/Stereoset.jpg
tech:
  - NLP
  - LLMs
  - Knowledge Distillation
  - Model Editing (MEND)
---

<div class="detail-figure">
  <img src=\"{{ '/images/projects/Stereoset.jpg' | relative_url }}\" alt="Uncovering Bias in Language Models">
</div>

### Overview

Investigated the mechanisms underlying stereotypical text generation in pretrained language models using the **StereoSet** benchmark across four bias dimensions: gender, profession, race, and religion.

### Key Contributions

- Evaluated stereotype scores and language modeling quality across **T5, GPT, BERT, and BART**.
- Applied **Model Editor Networks with Gradient Decomposition (MEND)** alongside a **multi-teacher knowledge distillation** architecture to suppress stereotypical associations while preserving downstream language modeling capability.
