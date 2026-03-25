---
aliases:
  - ISENSEE2021
  - "nnU-Net"
year: 2021
hasTopic:
  - "[[segmentation-unlearning]]"
author:
  - "[[Fabian Isensee]]"
  - "[[Paul F. Jaeger]]"
  - "[[Simon A. A. Kohl]]"
  - "[[Jens Petersen]]"
  - "[[Klaus H. Maier-Hein]]"
project: []
publishedIn: "[[Nature Methods]]"
citeKey: ISENSEE2021
url: https://www.semanticscholar.org/paper/f28e387d4229c5f690ce4570a391c0f47e7155c7
pdfPath: "[[Files/segmentation-unlearning/nnU-Net a self-configuring method for deep learning-based biomedical image segme.pdf]]"
semantic_scholar_id: "f28e387d4229c5f690ce4570a391c0f47e7155c7"
citation_count: 8054
influential_citation_count: 777
tldr: "nnU-Net is a self-configuring deep learning framework that automatically adapts preprocessing, architecture, training, and post-processing to any biomedical segmentation dataset, achieving SOTA on 19 public challenges without manual tuning."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Biomedical imaging is a driver of scientific discovery and core component of medical care, currently stimulated by the field of deep learning. While semantic segmentation algorithms enable 3D image analysis and quantification in many applications, the design of respective specialised solutions is non-trivial and highly dependent on dataset properties and hardware conditions. We propose nnU-Net, a deep learning framework that condenses the current domain knowledge and autonomously takes the key decisions required to transfer a basic architecture to different datasets and segmentation tasks. Without manual tuning, nnU-Net surpasses most specialised deep learning pipelines in 19 public international competitions and sets a new state of the art in the majority of the 49 tasks.

## Summary

nnU-Net ("no-new-Net") is a self-configuring framework for biomedical image segmentation that systematically automates the design choices typically requiring manual expert tuning. Rather than proposing novel architectures, nnU-Net demonstrates that a well-configured plain U-Net outperforms most specialized methods.

The framework introduces two key abstractions: a **dataset fingerprint** (image sizes, spacing, class ratios) and a **pipeline fingerprint** (architecture, preprocessing, training, post-processing choices). Heuristic rules automatically map dataset fingerprints to high-quality pipeline fingerprints. Three configurations (2D U-Net, 3D U-Net, 3D U-Net cascade) are trained with 5-fold cross-validation, and the best is selected automatically.

nnU-Net was evaluated on 19 datasets across 49 segmentation tasks spanning MRI, CT, and electron microscopy, achieving SOTA or near-SOTA on all without any manual intervention.

## Key Contributions

- **Dataset fingerprint → pipeline fingerprint mapping**: Heuristic rules automatically determine preprocessing, architecture topology, patch size, batch size, and post-processing from dataset properties
- **Three-tier architecture search**: 2D, 3D full-resolution, and 3D cascade configurations are compared via cross-validation
- **Demonstrates hidden potential in systematic configuration**: A plain U-Net with proper configuration consistently outperforms specialized architectures
- **Open-source framework**: Enables out-of-the-box SOTA segmentation for non-experts

## Methodology

nnU-Net's pipeline fingerprint is divided into:
- **Blueprint parameters**: Fixed design choices (U-Net-like architecture, combined Dice + CE loss, data augmentation suite)
- **Inferred parameters**: Data-dependent choices derived by heuristic rules (network topology, patch/batch size, preprocessing)
- **Empirical parameters**: Determined via cross-validation (best configuration, post-processing, ensembling)

The framework generates three pipeline variants, trains each with 5-fold cross-validation, and selects the optimal single model or ensemble.

## Key Findings

- Proper configuration of a plain U-Net beats most specialized architectures across 19 challenges
- nnU-Net handles a vast variety of target structures: organs, tumors, lesions, cellular structures
- Works across modalities (MRI, CT, EM) and dimensionalities (2D, 3D) without modification
- Post-processing (non-largest component suppression) provides measurable gains on some tasks

## Important References

1. [[U-Net Convolutional Networks for Biomedical Image Segmentation]] — Base architecture that nnU-Net systematically configures
2. [[V-Net Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation]] — 3D extension of U-Net used as building block
3. [[Medical Segmentation Decathlon]] — 10-task benchmark where nnU-Net methodology was initially developed

## Atomic Notes

- [[self-configuring segmentation]]
- [[dataset fingerprint]]

---
#source/paper
