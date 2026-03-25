---
aliases:
  - "MC Dropout"
  - "Bayesian uncertainty estimation"
isA:
  - "[[uncertainty estimation]]"
Created: "[[25-03-2026]]"
---

Monte Carlo Dropout is a practical technique for estimating predictive uncertainty in deep neural networks by performing multiple stochastic forward passes with dropout enabled at inference time. It was shown by Gal & Ghahramani (2016) to approximate Bayesian inference: each dropout mask samples a different sub-network, and the variance across predictions approximates the posterior predictive uncertainty.

In the context of [[uncertainty-aware mean teacher|UA-MT]] for semi-supervised segmentation, MC Dropout is applied to the teacher model. For each input, $T$ stochastic forward passes produce $T$ softmax probability vectors per voxel. The **predictive entropy** is used as the uncertainty measure:

$$u = -\sum_c \mu_c \log \mu_c, \quad \text{where } \mu_c = \frac{1}{T} \sum_t \mathbf{p}_t^c$$

Voxels with high uncertainty (near $\ln 2$ for binary segmentation) correspond to regions where the teacher is inconsistent across forward passes — typically near object boundaries or ambiguous anatomy. These uncertain predictions are excluded from the consistency loss to prevent the student from learning unreliable targets.

## Key Properties

- Computationally cheap: only requires enabling dropout during inference (no architectural changes)
- Provides voxel-level uncertainty maps for spatial interpretation
- Predictive entropy has a fixed range [0, $\ln C$] where $C$ is the number of classes
- In UA-MT, $T = 8$ forward passes are used, balancing estimation quality with computational cost

---
#concept
