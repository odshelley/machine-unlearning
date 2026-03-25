---
aliases:
  - "pipeline fingerprint"
isA:
  - "[[self-configuring segmentation]]"
Created: "[[25-03-2026]]"
---

A dataset fingerprint is a standardized representation of the key properties of a biomedical image segmentation dataset, introduced in [[nnU-Net a self-configuring method for deep learning-based biomedical image segmentation|nnU-Net]]. It captures information such as image sizes, voxel spacing, number of training cases, class ratios, and imaging modality. This fingerprint is the input to the heuristic rule system that generates the corresponding **pipeline fingerprint** — the complete set of design decisions (preprocessing, architecture, training schedule, post-processing) for the segmentation pipeline.

The pipeline fingerprint has three levels of parameters:
1. **Blueprint parameters**: Data-independent defaults (U-Net-like architecture, combined Dice + cross-entropy loss, standard augmentation)
2. **Inferred parameters**: Determined by heuristic rules from the dataset fingerprint (target spacing, patch size, batch size, network topology)
3. **Empirical parameters**: Determined via cross-validation (best configuration among 2D/3D/cascade, post-processing, ensembling)

## Key Properties

- The dataset fingerprint captures co-dependent choices: target spacing affects image size, which affects patch size, which affects batch size, which must fit GPU memory
- nnU-Net strips users of the burden of manually resolving these co-dependencies
- The separation into fingerprint levels enables systematic adaptation to unseen datasets without re-optimization

---
#concept
