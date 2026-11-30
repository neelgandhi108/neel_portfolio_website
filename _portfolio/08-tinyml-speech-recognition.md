---
title: "TinyML Speech Recognition"
excerpt: "Edge AI keyword spotting model (tinyConv) trained on the Speech Commands dataset with 99.5% accuracy, quantized via TFLite and compiled to a hexdump for microcontroller deployment."
collection: portfolio
thumbnail: /images/projects/TINYML.jpg
report: "https://drive.google.com/file/d/1nISPTo7Xmn58E3-5_o4A1eUO-LRuZkJN/view"
tech:
  - TinyML
  - Edge AI
  - TensorFlow Lite
---

<div class="detail-figure">
  <img src=\"{{ '/images/projects/TINYML.jpg' | relative_url }}\" alt="TinyML Speech Recognition">
</div>

### Overview

Engineered an ultra-lightweight embedded acoustic keyword-spotting system achieving **99.5% accuracy** on the **Speech Commands** dataset for low-power edge hardware.

### Key Contributions

- Designed and trained a compact **tinyConv** neural network in TensorFlow for real-time vocal sound-wave classification.
- Quantized and optimized the model with **TensorFlow Lite (TFLite)** and converted it into a C hexdump for on-device microcontroller deployment.
