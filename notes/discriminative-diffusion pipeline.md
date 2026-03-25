---
aliases:
  - "two-stage segmentation pipeline"
  - "segmentor-refiner pipeline"
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[diffusion models]]"
isA:
  - "[[design pattern]]"
Created: "[[25-03-2026]]"
---

The discriminative-diffusion pipeline is a design pattern for medical image segmentation in which a discriminative segmentation model produces an initial prediction that is subsequently refined by a generative diffusion model. This pattern has been instantiated in several recent works:

- **[[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation|HiDiff]]** (Chen et al., 2024): MERIT segmentor + binary Bernoulli diffusion refiner with [[alternate-collaborative training]]
- **PD-DDPM** (Guo et al., 2022): Pre-segmentation via discriminative model + Gaussian DDPM refinement
- **MedSegDiff-V2** (Wu et al., 2023): Discriminative segmentor + Gaussian diffusion with transformer backbone
- **BerDiff** (Chen et al., 2023): Preliminary version of HiDiff with Bernoulli diffusion but without the hybrid framework

## Structural Analysis for Rebuttal

This pipeline is structurally analogous to an **unlearning-as-refinement** approach:

| Aspect | Discriminative-Diffusion Pipeline | Unlearning-as-Refinement |
|--------|-----------------------------------|--------------------------|
| Stage 1 output | Prior segmentation mask | Shortcut-contaminated prediction |
| Stage 2 role | Refine mask toward true distribution | Correct shortcut-driven errors |
| Error targeting | Implicit (all errors equally) | Explicit (shortcut errors only) |
| Training signal | Ground-truth mask | Forget set / shortcut annotations |
| Evaluation focus | Dice, HD95 overall | Worst-group accuracy, retain accuracy |

The key gap: discriminative-diffusion pipelines improve overall segmentation quality but cannot *selectively* address shortcut-driven errors. An unlearning-aware refinement stage would condition on an error/shortcut map to achieve targeted correction.

## Performance Summary (HiDiff)

| Dataset | Modality | Dice | HD95 |
|---------|----------|------|------|
| Synapse | CT | 84.94 | 13.42 |
| BraTS-2021 | MRI | 85.80 | 3.14 |
| Kvasir-SEG | Endoscopy | 96.29 | 11.08 |
| CVC-ClinicDB | Endoscopy | 96.21 | 5.36 |
| DRIVE | Fundus | 81.72 | 4.33 |
| CHASE_DB1 | Fundus | 82.13 | 13.18 |

---
#concept
