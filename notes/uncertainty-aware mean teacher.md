---
aliases:
  - "UA-MT"
isA:
  - "[[semi-supervised segmentation]]"
Created: "[[25-03-2026]]"
---

The uncertainty-aware mean teacher (UA-MT) is a semi-supervised learning framework for medical image segmentation introduced in [[Uncertainty-aware Self-ensembling Model for Semi-supervised 3D Left Atrium Segmentation|Yu et al. (MICCAI 2019)]]. It extends the standard Mean Teacher paradigm by incorporating uncertainty estimation to guide which teacher predictions the student should learn from.

In the standard Mean Teacher, the teacher's weights are an exponential moving average (EMA) of the student: $\theta'_t = \alpha \theta'_{t-1} + (1-\alpha) \theta_t$. The student minimizes both a supervised loss on labeled data and a consistency loss encouraging agreement with teacher predictions on all data. However, teacher predictions on unlabeled data may be unreliable, especially near ambiguous boundaries.

UA-MT addresses this by using **Monte Carlo Dropout** on the teacher to estimate per-voxel uncertainty. The teacher performs $T$ stochastic forward passes, yielding predictions $\{\mathbf{p}_t\}_{t=1}^T$. The predictive entropy $u = -\sum_c \mu_c \log \mu_c$ (where $\mu_c = \frac{1}{T}\sum_t \mathbf{p}_t^c$) serves as the uncertainty measure. The consistency loss is then masked to include only voxels with uncertainty below threshold $H$:

$$\mathcal{L}_c(f', f) = \frac{\sum_v \mathbb{I}(u_v < H) \|f'_v - f_v\|^2}{\sum_v \mathbb{I}(u_v < H)}$$

The threshold $H$ is ramped up during training via a Gaussian schedule, enabling the student to gradually learn from uncertain regions as training stabilizes.

## Key Properties

- Achieves 88.88% Dice with 20% labeled data on LA segmentation (vs. 91.14% fully supervised)
- Uncertainty maps correctly highlight boundaries and ambiguous anatomical regions
- Architecture-agnostic: works with any backbone (originally V-Net)
- 1,150+ citations — foundational work for semi-supervised medical segmentation

---
#method
