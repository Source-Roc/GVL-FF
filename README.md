# GVL-FF
GVL-FF: Fusing Features from Generative Vision–Language Models for Wheat Disease and Pest Diagnosis.

<div align="center">

# GVL-FF: Fusing Generative Vision-Language Model Features for Wheat Pest and Disease Diagnosis

<p>
  <b>English</b> | <a href="README_zh.md">简体中文</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Status-Under%20Review-orange" alt="Status">
  <img src="https://img.shields.io/badge/Python-3.10+-blue" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-2.8-ee4c2c" alt="PyTorch">
  <img src="https://img.shields.io/badge/Code-Coming%20Soon-lightgrey" alt="Code">
</p>

</div>

## Overview

**GVL-FF** (**G**enerative **V**ision-**L**anguage **F**eature **F**usion) is a multimodal diagnostic framework for field wheat pest and disease diagnosis. While generating human-readable symptom descriptions with a frozen vision-language model (VLM), GVL-FF directly extracts internal continuous visual features and description-generation hidden states for downstream classification, eliminating external text re-encoding and preserving generation context.

An **Attention-Mamba Gated Fusion (AMGF)** module further performs four-layer alternating bidirectional Cross-Attention and Cross-Mamba interaction, followed by pooling and visual residual gating to suppress redundant information and improve discrimination among visually similar wheat pests and diseases.

<!-- Optional: upload your Fig. 4 architecture image to assets/framework.png and uncomment below -->
<!-- <p align="center"><img src="assets/framework.png" width="90%"></p> -->

## Highlights

- **Direct Internal VLM Feature Reuse:** Eliminates external text re-encoding and manual description dependency at inference time, producing both diagnostic predictions and readable symptom descriptions from a single field image.
- **Attention-Mamba Gated Fusion (AMGF):** Four-layer alternating `Attention–Mamba–Attention–Mamba` interaction balances local symptom matching with global context propagation, coupled with visual residual gating to filter redundant text cues.
- **High Accuracy & Low Training Overhead:** Achieves **96.39% Accuracy** and **95.64% F1-score** on our 13-class wheat pest and disease dataset (15,800 image-text pairs) with only **31.64 M** trainable parameters, and generalizes strongly to the soybean leaf disease dataset ASDID (**98.84% Accuracy**, **98.73% F1-score**).

## Main Results

| Dataset | Classes | Samples | Accuracy (%) | Precision (%) | Recall (%) | F1-score (%) | Trainable Params |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Wheat Pest & Disease (Ours) | 13 | 15,800 | **96.39** | **96.05** | **95.29** | **95.64** | 31.64 M |
| ASDID Soybean Leaf Disease | 7 | 8,614 | **98.84** | **98.47** | **99.02** | **98.73** | 31.64 M |

## Release Plan

The manuscript is currently under review. We will release the following resources upon paper acceptance:

- [ ] Training and inference code for GVL-FF and AMGF
- [ ] Pre-trained fusion model checkpoints
- [ ] Dataset split lists and expert-verified symptom description metadata

## Citation

If you find this work helpful, please consider citing our paper (BibTeX will be updated upon publication):

```bibtex
@article{gvlff2026,
  title   = {GVL-FF: Fusing Generative Vision-Language Model Features for Wheat Pest and Disease Diagnosis},
  journal = {Under Review},
  year    = {2026}
}
