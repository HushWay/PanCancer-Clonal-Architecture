# A Multidimensional Atlas of Pan-Cancer Clonal Architecture

> 🧬 **Consensus Subclonal Inference and Phylogenetic Reconstruction Framework**

[![Status: Under Review](https://img.shields.io/badge/Status-Under_Review-B31B1B?style=flat-square)]()
[![Language](https://img.shields.io/badge/Language-R_(99.9%25)-276DC3?style=flat-square&logo=R)]()
[![Methodology](https://img.shields.io/badge/Method-Phylogenetic_Reconstruction-005A9C?style=flat-square)]()

Welcome! This repository serves as the structural and methodological demonstration for our comprehensive pipeline designed to reconstruct and quantify tumor evolutionary histories. 

This framework was successfully applied to systematically profile the evolutionary histories of **>10,000 tumors across 33 cancer types**.

---

## ⚠️ Important Notice (Data & Code Availability)
*Our manuscript is currently **under review at Genome Medicine**. To comply with journal embargo policies and protect intellectual property, the core source code (comprising >1,500 commits) and raw analytical pipelines remain **PRIVATE** until publication.*

*This repository outlines the computational architecture, quantitative metrics, and visualization paradigms developed in this study.*

---

## ✨ Core Computational Framework

Traditional subclonal inference methods often suffer from single-model biases. To overcome this, our pipeline leverages a highly robust **Consensus Subclonal Inference Framework**:

1. **Multi-Algorithm Integration:** Systematically integrates **7 independent computational algorithms** to resolve clonal structures from bulk sequencing data.
2. **Constraint-based Phylogenetic Reconstruction:** Applies the pigeonhole principle and consensus voting strategies to accurately reconstruct the spatiotemporal phylogenetic trees of tumor sub-clones.
3. **Temporal Evolutionary Mapping:** Decodes the temporal sequence of somatic events, driver mutations, and their co-occurrence patterns along specific clonal lineages.

---

## 📊 6 Novel Quantitative Metrics

We established a systematic set of 6 ecologically-inspired quantitative metrics across 3 interpretable dimensions to evaluate pan-cancer clonal architecture:

* 🌳 **Clonal Diversity:** Reflects the branching potential and evolutionary expansions within the tumor.
* 👑 **Clonal Dominance:** Indicates the presence and strength of selective sweeps driven by specific sub-clones.
* 🧬 **Mutational Heterogeneity:** Captures the ongoing diversification and genomic instability at the subclonal level.

---

## 📸 Analytical Output Gallery (Preview)

![overview of workflow](https://raw.githubusercontent.com/HushWay/Typora-img/main/Fig.1.png)
![multiple dimential clonal architecture](https://raw.githubusercontent.com/HushWay/Typora-img/main/%E5%85%8B%E9%9A%86%E7%BB%93%E6%9E%84%E6%8C%87%E6%A0%87%E7%A4%BA%E6%84%8F%E5%9B%BE.png)

---

## 💻 Tech Stack & Dependencies

The entire analytical pipeline is written in highly optimized **R**, utilizing robust statistical and genomic packages:
- **Genomic Analysis:** (List a few key R packages you used, e.g., `GenomicRanges`, `VariantAnnotation`, etc.)
- **Phylogenetics & Math:** (e.g., `ape`, `igraph`)
- **Data Wrangling & Visualization:** `tidyverse`, `ggplot2`, `ComplexHeatmap`

---
**Lead Developer / Bioinformatician:** [Wei Liu](https://github.com/HushWay)
