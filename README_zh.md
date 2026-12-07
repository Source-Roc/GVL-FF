<div align="center">

# GVL-FF：融合生成式视觉语言模型特征的小麦病虫害诊断方法

<p>
  <a href="README.md">English</a> | <b>简体中文</b>
</p>

<p>
  <img src="https://img.shields.io/badge/状态-审稿中-orange" alt="状态">
  <img src="https://img.shields.io/badge/Python-3.10+-blue" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-2.8-ee4c2c" alt="PyTorch">
  <img src="https://img.shields.io/badge/代码-录用后开源-lightgrey" alt="代码">
</p>

</div>

## 项目简介

**GVL-FF**（Generative Vision-Language Feature Fusion）是一种面向自然田间场景的小麦病虫害多模态诊断框架。该框架在利用冻结视觉语言模型（VLM）生成可读症状描述的同时，直接提取内部的连续视觉特征与描述生成阶段的隐藏状态用于下游分类，省去了外部文本重编码环节，保留了生成过程中的上下文语义。

在此基础上，框架设计了**注意力与状态空间门控融合模块（AMGF）**，通过双向交叉注意力（Cross-Attention）与双向交叉状态空间（Cross-Mamba）的四层交替交互兼顾局部症状匹配与全局上下文传递，并经池化与视觉残差门控抑制冗余信息，在输出症状描述的同时实现相似小麦病虫害的准确诊断。

<!-- 可选：将论文图 4 上传至 assets/framework.png 后取消下方注释 -->
<!-- <p align="center"><img src="assets/framework.png" width="90%"></p> -->

## 核心亮点

- **直接复用视觉语言模型内部表征**：摆脱推理阶段对人工症状描述的依赖，省去外部文本重编码带来的信息丢失，仅凭田间图像即可同步输出诊断类别与症状参考。
- **注意力与状态空间门控融合（AMGF）**：采用四层交替交互（`Attention–Mamba–Attention–Mamba`）兼顾局部症状匹配与全局上下文传递，并借助视觉残差门控过滤生成描述中的冗余干扰。
- **高精度与低训练开销**：在自建 13 类、15,800 对样本的小麦病虫害图文数据集上，仅以 **31.64 M** 可训练参数即取得 **96.39% 准确率**与 **95.64% F1 分数**；在 ASDID 大豆叶部病害数据集上亦取得 **98.84% 准确率**与 **98.73% F1 分数**，具备良好的跨作物泛化能力。

## 主要实验结果

| 数据集 | 类别数 | 样本量 | Accuracy (%) | Precision (%) | Recall (%) | F1-score (%) | 可训练参数量 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 小麦病虫害图文数据集（本文） | 13 | 15,800 | **96.39** | **96.05** | **95.29** | **95.64** | 31.64 M |
| ASDID 大豆叶部病害数据集 | 7 | 8,614 | **98.84** | **98.47** | **99.02** | **98.73** | 31.64 M |

## 开源计划

论文目前处于审稿阶段，我们将在论文录用后陆续公开以下内容：

- [ ] GVL-FF 与 AMGF 完整训练及推理代码
- [ ] 预训练融合分类权重
- [ ] 数据集划分清单与专家核查的症状描述元数据

## 引用

如果本研究对您的工作有所帮助，欢迎引用（BibTeX 将在论文发表后更新）：

```bibtex
@article{gvlff2026,
  title   = {GVL-FF: Fusing Generative Vision-Language Model Features for Wheat Pest and Disease Diagnosis},
  journal = {Under Review},
  year    = {2026}
}
