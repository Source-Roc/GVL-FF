<div align="center">

# GVL-FF: Fusing Features from Generative Vision-Language Models for Wheat Pest and Disease Diagnosis

<p>
  <b>English</b> | <a href="README_zh.md">简体中文</a>
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.10-blue" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-2.8.0-ee4c2c" alt="PyTorch">
  <img src="https://img.shields.io/badge/CUDA-12.8-76B900" alt="CUDA">
  <img src="https://img.shields.io/badge/Code-Coming%20Soon-lightgrey" alt="Code">
</p>

</div>

## Overview

**GVL-FF** (**G**enerative **V**ision-**L**anguage **F**eature **F**usion) is a multimodal framework for wheat pest and disease diagnosis.

Given a field image and a fixed prompt, a frozen general-purpose vision-language model (VLM) generates a symptom description for users' reference. During this process, GVL-FF directly extracts both the internal visual features and the hidden states produced during symptom description generation from the same VLM. These representations are used for downstream classification without external text re-encoding.

GVL-FF keeps the VLM parameters frozen and trains only a downstream task network using images and their class labels. No additional symptom description supervision or domain-specific fine-tuning of the VLM is required.

The **Attention-Mamba Gated Fusion (AMGF)** module integrates visual and language features through four interaction layers that alternate between bidirectional cross-attention and bidirectional cross-modal state-space modeling. After pooling each feature stream separately, a gated readout adds dynamically weighted language features to the visual features for classification.

<!-- Framework architecture (Fig. 3 in the manuscript) -->
<!--
<p align="center">
  <img src="assets/framework.png" width="95%" alt="Overall architecture of GVL-FF">
</p>
-->

## Highlights

- **Direct use of internal VLM representations**  
  GVL-FF directly fuses internal visual features with the hidden states produced during symptom description generation, eliminating the need for external text re-encoding.

- **Training with image class labels alone**  
  The general-purpose VLM remains frozen. Only the downstream task network is trained, using image class labels as the sole source of supervision.

- **Attention-Mamba Gated Fusion**  
  Four alternating interaction layers (`Attention–Mamba–Attention–Mamba`) combine local symptom feature matching with global context propagation. A gated readout dynamically regulates the contribution of language features to classification.

- **Class predictions and symptom descriptions**  
  GVL-FF provides both a predicted class and a human-readable symptom description from a single field image, allowing users to cross-check the prediction against the original image.

- **Diagnostic performance and cross-crop applicability**  
  GVL-FF achieves **96.39% accuracy** and a **95.64% F1-score** on the wheat test set with **31.64 million trainable parameters**. Supplementary experiments on soybean leaf diseases further demonstrate the framework's cross-crop applicability.

## Main Results

| Dataset | Classes | Images | Accuracy (%) | Precision (%) | Recall (%) | F1-score (%) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| Wheat pest and disease dataset | 13 | 15,800 | **96.39** | **96.05** | **95.29** | **95.64** |
| ASDID soybean leaf disease dataset | 7 | 8,614 | **98.84** | **98.47** | **99.02** | **98.73** |

Precision, recall, and F1-score are macro-averaged. Image counts refer to the complete datasets used in the experiments, and all performance metrics are reported on the corresponding test sets.

For the soybean experiments, the VLM remained frozen, and the downstream task network was retrained using soybean leaf images and their class labels.

## Experimental Setup

| Configuration | Setting |
| :--- | :--- |
| VLM backbone | Qwen3-VL-4B-Instruct |
| VLM parameters | Frozen |
| Fusion module | AMGF |
| Interaction architecture | AMAM |
| Interaction layers | 4 |
| Trainable parameters (wheat) | 31.64 M |
| Optimizer | AdamW |
| Initial learning rate | 1 × 10⁻⁴ |
| Effective batch size | 128 |
| Maximum training epochs | 50 |
| Loss function | Weighted combination of cross-entropy and focal loss |
| Python | 3.10.18 |
| PyTorch | 2.8.0 |
| CUDA | 12.8 |

## Code Availability

The source code for GVL-FF will be made publicly available in this repository upon acceptance of the manuscript.

## Data Availability

The datasets compiled for this study are available from the authors by email upon reasonable request.

## Citation

If you find this work useful for your research, please consider citing our paper.

The full citation and BibTeX entry will be added upon publication.
