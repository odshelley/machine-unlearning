---
aliases:
  - "object-background disentanglement"
hasTopic:
  - "[[weakly-supervised-segmentation]]"
isA:
  - "[[representation learning]]"
Created: "[[25-03-2026]]"
---

Feature disentanglement for weakly supervised semantic segmentation (WSSS) refers to techniques that separate learned representations into object-relevant and background components. This separation enables targeted manipulation of each component to reduce shortcut learning — the tendency for classifiers to exploit spurious object-background co-occurrences (e.g., "aeroplane" always appearing with "sky") rather than learning discriminative object features.

In [[Learning to Detour Shortcut Mitigating Augmentation for Weakly Supervised Semantic Segmentation|SMA (Kwon et al. 2024)]], disentanglement is achieved via two spatial attention aggregators $M_o$ and $M_b$ applied to backbone features $z_i$. Each aggregator uses $1 \times 1$ convolutions + softmax to produce spatial importance maps $o_i$ (object) and $b_i$ (background). The disentangled representations $z_i^o = m(o_i \otimes z_i^T)$ and $z_i^b = m(b_i \otimes z_i^T)$ are enforced to be mutually exclusive through: (1) classification loss — $z^o$ predicts class label $y$, $z^b$ predicts zero vector; (2) contrastive loss — pushes cosine similarity between $z^o$ and $z^b$ toward zero.

Related work includes $C^2$AM which uses class-agnostic contrastive learning, and ICD which uses an intra-class discriminator. SMA differs by explicitly disentangling and bidirectionally shuffling features.

## Key Details

- Background features are extracted from **shallow layers** of the backbone (richer in low-level context)
- Disentangled features are $1 \times C$ vectors (channel-dimensional), aggregated from spatial $d \times hw$ attention maps
- Contrastive loss: $L_{contr} = -\frac{1}{N}\sum_i \log(1 - sim(z_i^o, z_i^b))$
- Augmentation starts after epoch $t_{aug} = 6$ to allow initial separation before shuffling

---
#concept
