---
title: "Low-Light Image Enhancement"
excerpt: "Multi-GPU TensorFlow implementation of MIRNet-v2 for low-light image restoration on the LoL dataset with tf.data and tf.distribute.Strategy, improving PSNR and SSIM."
collection: portfolio
thumbnail: /images/projects/LowLight.jpg
github: "https://github.com/neelgandhi108/low-light-image-enhancement"
tech:
  - TensorFlow
  - Computer Vision
  - Multi-GPU Training
---

<div class="detail-figure">
  <img src=\"{{ '/images/projects/LowLight.jpg' | relative_url }}\" alt="Low-Light Image Enhancement MIRNet-v2">
</div>

### Overview

Implemented the **MIRNet-v2** fully-convolutional multi-scale architecture for low-light image restoration on the **LoL (Low-Light)** dataset, learning enriched multi-resolution contextual features for noise suppression and exposure recovery.

### Key Contributions

- Built high-throughput input pipelines using TensorFlow's `tf.data` API and scaled training across multiple GPUs with `tf.distribute.Strategy`.
- Achieved improved **PSNR** and **SSIM** image restoration metrics on low-light benchmarks.
