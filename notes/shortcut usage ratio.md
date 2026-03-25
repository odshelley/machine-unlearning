---
aliases:
  - "SUR"
  - "background attribution ratio"
  - "BAR"
hasTopic:
  - "[[segmentation-unlearning]]"
isA:
  - "[[evaluation metric]]"
Created: "[[25-03-2026]]"
---

The Shortcut Usage Ratio (SUR) and Background Attribution Ratio (BAR) are attribution-based metrics introduced in [[Learning to Detour Shortcut Mitigating Augmentation for Weakly Supervised Semantic Segmentation|Kwon et al. (WACV 2024)]] to quantify the degree to which a classifier relies on shortcut features.

Both metrics use Integrated Gradients (IG) to compute per-pixel attribution scores $I(x_i)$, measuring each pixel's contribution to the model's prediction. The image is partitioned into object region $R_o$ and background region $R_b$ using ground-truth segmentation masks.

**SUR** (higher is better) measures the ratio of object-region attributions to background-region attributions:
$$SUR(x) = \frac{\sum_{i \in R_o} I(x_i)}{\sum_{i \in R_b} I(x_i)}$$

**BAR** (lower is better) measures the fraction of total attribution coming from the background:
$$BAR(x) = \frac{\sum_{i \in R_b} I(x_i)}{\sum_{i} I(x_i)}$$

A model with high SUR and low BAR focuses on the target object rather than contextual shortcuts.

## Key Details

- Requires ground-truth segmentation masks for evaluation (not available during training in WSSS)
- Evaluated on 5 common object-background pairs in PASCAL VOC: aeroplane/sky, sheep/grass, cow/grass, boat/water, train/track
- SMA achieves highest SUR and lowest BAR across all pairs vs. Mixup, CutMix, CDA
- These metrics are **empirical** and **per-image** — unlike [[global spurious mutual information]] which provides certified worst-case bounds

---
#concept
