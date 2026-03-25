---
aliases:
  - LI2020
  - "DivideMix"
year: 2020
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[machine-unlearning]]"
author:
  - "[[Junnan Li]]"
  - "[[Richard Socher]]"
  - "[[Steven C.H. Hoi]]"
project: []
publishedIn: "[[ICLR]]"
citeKey: LI2020
url: https://www.semanticscholar.org/paper/ce435482acc0e195be8d8f002b2655b4c7b08be6
pdfPath: "[[Files/segmentation-unlearning/DivideMix Learning with Noisy Labels as Semi-supervised Learning.pdf]]"
semantic_scholar_id: "ce435482acc0e195be8d8f002b2655b4c7b08be6"
citation_count: 1278
influential_citation_count: 334
tldr: "DivideMix models per-sample loss with a GMM to dynamically divide training data into clean (labeled) and noisy (unlabeled) sets, then trains on both via semi-supervised learning with co-divide, label co-refinement, and label co-guessing."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Deep neural networks are known to be annotation-hungry. Numerous efforts have been devoted to reducing the annotation cost when learning with deep networks. Two prominent directions include learning with noisy labels and semi-supervised learning by exploiting unlabeled data. In this work, we propose DivideMix, a novel framework for learning with noisy labels by leveraging semi-supervised learning techniques. In particular, DivideMix models the per-sample loss distribution with a mixture model to dynamically divide the training data into a labeled set with clean samples and an unlabeled set with noisy samples, and trains the model on both the labeled and unlabeled data in a semi-supervised manner. To avoid confirmation bias, we simultaneously train two diverged networks where each network uses the dataset division from the other network. During the semi-supervised training phase, we improve the MixMatch strategy by performing label co-refinement and label co-guessing on labeled and unlabeled samples, respectively.

## Summary

DivideMix is a foundational method for learning with noisy labels that bridges noisy label learning (NLL) and semi-supervised learning (SSL). The core insight is that samples identified as noisy can be treated as unlabeled data and leveraged through SSL techniques rather than simply discarded or down-weighted.

The method operates in two stages per epoch: (1) **Co-divide**: fit a two-component Gaussian Mixture Model to the per-sample loss distribution to separate likely clean from likely noisy samples; (2) **MixMatch with co-refinement**: train on both clean (labeled) and noisy (unlabeled) sets using an improved MixMatch strategy. Two networks are trained simultaneously with cross-division to avoid confirmation bias.

DivideMix achieves SOTA on CIFAR-10/100 with symmetric and asymmetric noise, and on the real-world Clothing1M dataset. It handles up to 90% symmetric noise on CIFAR-10 with minimal degradation.

## Key Contributions

- **Co-divide**: Two diverged networks use each other's GMM-based data division to avoid confirmation bias in self-training
- **Label co-refinement**: For clean samples, ground-truth labels are linearly combined with network predictions guided by the other network's clean probability
- **Label co-guessing**: For noisy samples, both networks' predictions are averaged to produce more reliable guessed labels
- **Confidence penalty**: Negative entropy term during warm-up prevents overconfident predictions that would undermine GMM fitting under asymmetric noise

## Methodology

The algorithm trains two networks $\theta^{(1)}, \theta^{(2)}$ simultaneously:

1. **Warm-up** (few epochs): Standard cross-entropy with confidence penalty $-\mathcal{H}$
2. **Co-divide** (each epoch): Network $k$'s per-sample loss is modeled by a 2-component GMM. Samples with clean probability $w_i \geq \tau$ form the labeled set $\mathcal{X}^{(k)}$; the rest form the unlabeled set $\mathcal{U}^{(k)}$
3. **MixMatch training**: Each network trains on the other's data division with label co-refinement ($\bar{y}_b = w_b y_b + (1-w_b) p_b$) and label co-guessing for unlabeled samples

The total loss combines labeled cross-entropy, unlabeled consistency, and a regularization term.

## Key Findings

- GMM-based division is more effective than BMM (Beta Mixture Model) for separating clean/noisy loss distributions
- Co-divide with two networks substantially outperforms single-network approaches
- DivideMix maintains >90% accuracy on CIFAR-10 even with 90% symmetric noise
- On real-world Clothing1M (noisy web-crawled labels), achieves 74.76% accuracy

## Important References

1. [[MixMatch A Holistic Approach to Semi-Supervised Learning]] — SSL framework that DivideMix builds upon
2. [[Co-teaching Robust Training of Deep Neural Networks with Extremely Noisy Labels]] — Predecessor that selects small-loss samples across two networks
3. [[Understanding Deep Learning Requires Rethinking Generalization]] — Shows DNNs can memorize random labels, motivating noise-robust training

## Atomic Notes

- [[co-divide by loss modeling]]
- [[label co-refinement]]

---
#source/paper
