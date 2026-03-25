---
aliases:
  - YU2019
  - "UA-MT"
year: 2019
hasTopic:
  - "[[segmentation-unlearning]]"
author:
  - "[[Lequan Yu]]"
  - "[[Shujun Wang]]"
  - "[[Xiaomeng Li]]"
  - "[[Chi-Wing Fu]]"
  - "[[Pheng-Ann Heng]]"
project: []
publishedIn: "[[MICCAI]]"
citeKey: YU2019
url: https://www.semanticscholar.org/paper/2341bd2d21bff49fb5c985130a070a6e4092ea35
pdfPath: "[[Files/segmentation-unlearning/Uncertainty-aware Self-ensembling Model for Semi-supervised 3D Left Atrium Segme.pdf]]"
semantic_scholar_id: "2341bd2d21bff49fb5c985130a070a6e4092ea35"
citation_count: 1150
influential_citation_count: 201
tldr: "Introduces UA-MT, an uncertainty-aware mean teacher framework for semi-supervised 3D medical image segmentation that uses Monte Carlo Dropout to estimate prediction uncertainty and guide consistency regularization, achieving 88.88% Dice with only 20% labeled data."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Training deep convolutional neural networks usually requires a large amount of labeled data. However, it is expensive and time-consuming to annotate data for medical image segmentation tasks. In this paper, we present a novel uncertainty-aware semi-supervised framework for left atrium segmentation from 3D MR images. Our framework can effectively leverage the unlabeled data by encouraging consistent predictions of the same input under different perturbations. Concretely, the framework consists of a student model and a teacher model, and the student model learns from the teacher model by minimizing a segmentation loss and a consistency loss with respect to the targets of the teacher model. We design a novel uncertainty-aware scheme to enable the student model to gradually learn from the meaningful and reliable targets by exploiting the uncertainty information.

## Summary

UA-MT (Uncertainty-Aware Mean Teacher) is a foundational semi-supervised learning framework for medical image segmentation. It extends the Mean Teacher paradigm by incorporating uncertainty estimation to filter unreliable pseudo-labels from the teacher network.

The framework consists of a student model trained on supervised and consistency losses, and a teacher model updated as an exponential moving average (EMA) of the student. The key innovation is using Monte Carlo Dropout on the teacher model to estimate per-voxel prediction uncertainty, then weighting the consistency loss to focus only on confident teacher predictions. This prevents the student from learning from unreliable targets, which is critical in medical imaging where boundary ambiguity is common.

Evaluated on the MICCAI 2018 Atrial Segmentation Challenge, UA-MT achieves 88.88% Dice with 20% labeled data (16 scans labeled, 64 unlabeled), approaching the fully-supervised performance of 91.14% Dice with all 80 scans.

## Key Contributions

- **Uncertainty-aware consistency loss**: Filters teacher predictions by uncertainty before computing consistency loss, preventing learning from unreliable targets
- **Monte Carlo Dropout uncertainty**: Teacher performs $T$ stochastic forward passes; predictive entropy serves as uncertainty estimate
- **Gradual learning**: Uncertainty threshold $H$ is ramped up during training, allowing the student to progressively learn from more uncertain regions
- **Strong semi-supervised performance**: 88.88% Dice with 20% labels vs. 91.14% fully supervised

## Methodology

1. **Student-teacher architecture**: Both share V-Net backbone; teacher weights updated via EMA: $\theta'_t = \alpha \theta'_{t-1} + (1-\alpha) \theta_t$
2. **Supervised loss**: Combined cross-entropy and Dice loss on labeled data
3. **Uncertainty estimation**: $T=8$ stochastic forward passes through teacher with MC Dropout; predictive entropy: $u = -\sum_c \mu_c \log \mu_c$
4. **Uncertainty-aware consistency loss**: $\mathcal{L}_c = \frac{\sum_v \mathbb{I}(u_v < H) \|f'_v - f_v\|^2}{\sum_v \mathbb{I}(u_v < H)}$
5. **Gaussian ramp-up**: $\lambda(t) = 0.1 \cdot e^{-5(1-t/t_{max})^2}$ controls balance between supervised and consistency losses; $H$ ramps from $\frac{3}{4} U_{max}$ to $U_{max}$

## Key Findings

- UA-MT achieves 88.88% Dice with 20% labels, outperforming Self-training (86.92%), DAN (87.52%), ASDNet (87.90%), and TCSE (88.15%)
- Uncertainty filtering provides +0.65% Dice over standard Mean Teacher (88.23%)
- With only 10% labels (8 scans), UA-MT achieves 84.25% vs. 79.99% supervised baseline
- Uncertainty maps correctly highlight boundaries and ambiguous regions (great vessels)

## Important References

1. [[Mean Teacher]] — Base mean teacher framework (EMA teacher-student) that UA-MT extends with uncertainty
2. [[What Uncertainties Do We Need in Bayesian Deep Learning for Computer Vision]] — MC Dropout uncertainty estimation used in UA-MT
3. [[Semi-supervised Learning for Network-based Cardiac MR Image Segmentation]] — Prior self-training approach for cardiac semi-supervised segmentation

## Atomic Notes

- [[uncertainty-aware mean teacher]]
- [[Monte Carlo Dropout uncertainty]]

---
#source/paper
