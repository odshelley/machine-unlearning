---
aliases:
  - KWON2024
  - "SMA"
  - "Shortcut Mitigating Augmentation"
year: 2024
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[weakly-supervised-segmentation]]"
author:
  - "[[JuneHyoung Kwon]]"
  - "[[Eunju Lee]]"
  - "[[Yunsung Cho]]"
  - "[[YoungBin Kim]]"
project: []
publishedIn: "[[WACV]]"
citeKey: KWON2024
url: https://arxiv.org/abs/2405.18148
semantic_scholar_id: ""
citation_count: 0
influential_citation_count: 0
tldr: "Proposes Shortcut Mitigating Augmentation (SMA) for weakly supervised semantic segmentation (WSSS), which disentangles object-relevant and background features and shuffles them to create synthetic object-background combinations, reducing shortcut reliance in CAM-based pipelines."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Weakly supervised semantic segmentation (WSSS) employing weak forms of labels has been actively studied to alleviate the annotation cost of acquiring pixel-level labels. However, classifiers trained on biased datasets tend to exploit shortcut features and make predictions based on spurious correlations between certain backgrounds and objects, leading to a poor generalization performance. In this paper, we propose shortcut mitigating augmentation (SMA) for WSSS, which generates synthetic representations of object-background combinations not seen in the training data to reduce the use of shortcut features. Our approach disentangles the object-relevant and background features. We then shuffle and combine the disentangled representations to create synthetic features of diverse object-background combinations. SMA-trained classifier depends less on contexts and focuses more on the target object when making predictions. In addition, we analyzed the behavior of the classifier on shortcut usage after applying our augmentation using an attribution method-based metric. The experimental results showed that compared to the existing augmentation method, the classifier trained with SMA employed more object-relevant information and less background information when identifying the target objects. By leveraging the shortcut mitigation effect of SMA, the mean Intersection over Union (mIoU) of the localization map and pseudo-mask were enhanced on the Pascal VOC 2012 and MS COCO 2014 datasets.

## Summary

SMA addresses shortcut learning in **weakly supervised semantic segmentation (WSSS)** — the task of producing pixel-level semantic masks using only **image-level class labels**. In WSSS, a classifier generates Class Activation Maps (CAMs) as initial seeds, which are then refined into pseudo-masks for training a segmentation network. The problem is that classifiers trained on biased datasets exploit spurious object-background co-occurrences (e.g., "aeroplane" always appears with "sky"), producing blurry CAMs that activate on background regions.

SMA's solution operates entirely in the **feature representation space during classifier training**. It uses two learned aggregators ($M_o$, $M_b$) with spatial attention to disentangle backbone features into object-relevant ($z^o$) and background ($z^b$) representations. These are separated via classification loss (object features predict class label $y$; background features predict zero vector) and contrastive loss (push $z^o$ and $z^b$ apart). The disentangled representations are then **shuffled across the mini-batch** — background features from one image are combined with object features from another — creating synthetic object-background combinations not seen in training. This forces the classifier to rely on object features rather than contextual shortcuts.

**Critical distinction for the [[segmentation-unlearning]] rebuttal:** SMA operates in a fundamentally different setting from our certified unlearning framework:
1. **Annotation regime**: SMA uses **image-level labels only** (the weakest supervision). Our framework uses **dense pixel-level labels** (coarse bounding-box masks).
2. **Pipeline stage**: SMA is a **training-time augmentation** applied to the CAM-generating classifier. Our method is a **post-training correction** applied to an already-trained segmentation model.
3. **Problem formulation**: SMA prevents shortcuts from forming during classifier training by diversifying feature representations. Our method **certifiably removes** shortcuts already learned by the segmentation model via the [[unlearning isomorphism]].
4. **Guarantees**: SMA provides **no formal guarantees** on shortcut reduction — it uses an attribution-based metric (SUR, BAR) to empirically measure shortcut usage. Our framework provides $(\varepsilon, \delta)$-certified bounds on [[global spurious mutual information]].
5. **Shortcut type**: SMA targets object-background co-occurrence bias in natural images (aeroplane-sky, sheep-grass). Our framework targets **dilation artefacts** from coarse segmentation masks in medical imaging.

## Key Contributions

- **Feature disentanglement**: Learns to separate object-relevant and background features using spatial attention aggregators + contrastive loss
- **Representation shuffling**: Creates synthetic object-background combinations by permuting disentangled features within mini-batches
- **Shortcut Usage Ratio (SUR)**: Attribution-based metric using Integrated Gradients to quantify the ratio of object-region vs. background-region attributions
- **Background Attribution Ratio (BAR)**: Complementary metric measuring background contribution to classification
- **Plug-in augmentation**: Can be applied on top of any existing WSSS method (PSA, IRN, AdvCAM, AMN)

## Methodology

1. **Feature extraction**: Backbone $\mathcal{F}$ (ResNet-50) produces feature map $z_i \in \mathbb{R}^{C \times h \times w}$
2. **Disentanglement**: Two aggregators $M_o$, $M_b$ with $1 \times 1$ convolutions + softmax produce spatial attention maps $o_i$, $b_i$; object representation $z_i^o = m(o_i \otimes z_i^T)$ and background $z_i^b = m(b_i \otimes z_i^T)$
3. **Classification loss**: $L_{cls} = BCE(f(z_i^o), y) + BCE(f(z_i^b), 0)$ — object features predict class, background features predict zero
4. **Contrastive loss**: $L_{contr} = -\frac{1}{N}\sum_i \log(1 - sim(z_i^o, z_i^b))$ — push representations apart
5. **Shuffling**: Permute $z^b$ across mini-batch to get $\hat{z}^b$; concatenate with $z^o$ to form synthetic $z^{sb} = [z^o, \hat{z}^b]$; also shuffle $z^o$ for bidirectional augmentation
6. **Shuffle loss**: $L_{shuffle} = BCE(f_s(z^{sb}), y) + BCE(f_s(z^{so}), \hat{y})$
7. **Total loss**: $L = L_{cls} + \lambda L_{contr} + L_{shuffle}$
8. **Training**: Augmentation applied after epoch $t_{aug}$ (set to 6) to allow initial disentanglement

**Evaluation metrics**: mIoU for localization maps (Seeds) and pseudo-masks; SUR and BAR for shortcut analysis

## Key Findings

- **PASCAL VOC 2012**: SMA + AMN achieves 72.7% seed mIoU (vs. 72.2 baseline), 70.8% test mIoU (vs. 69.6 AMN alone)
- **MS COCO 2014**: SMA + AMN achieves 45.9% val mIoU (vs. 44.7 AMN alone)
- **Consistent improvements** across all WSSS methods: PSA +3.1p seed, IRN +4.1p seed, AdvCAM +2.2p seed, AMN +2.3p seed
- **Shortcut reduction**: SMA achieves highest SUR (more object focus) and lowest BAR (less background reliance) across all 5 object-background pairs tested
- **Augmentation comparison**: SMA (52.4 seed mIoU) outperforms Mixup (49.0), CutMix (49.2), CDA (50.8), Cutout (48.9) on localization maps
- **Ablation**: Each loss component contributes: $L_{cls}$ +0.9p, $L_{contr}$ +0.6p, $L_{shuffle}^{\downarrow}$ +1.1p, $L_{shuffle}^{\uparrow}$ +1.5p
- **Bias-aligned analysis**: On bias-aligned images (e.g., aeroplane w/ sky), SMA consistently outperforms IRN baseline (87.34 vs 83.72 for aeroplane, 76.36 vs 75.05 for boat)

## Important References

1. [[Shortcut learning in deep neural networks]] — Geirhos et al. (Nature MI, 2020): foundational definition of shortcut learning that motivates SMA
2. [[Context Decoupling Augmentation for Weakly Supervised Semantic Segmentation]] — Su et al. (ICCV 2021): CDA baseline using copy-and-paste of pseudo-masks; SMA improves over CDA by operating in feature space
3. [[Anti-adversarially Manipulated Attributions for Weakly Supervised Semantic Segmentation]] — AdvCAM (CVPR 2021): strong WSSS baseline that SMA builds upon

## Atomic Notes

- [[shortcut mitigating augmentation]]
- [[feature disentanglement for WSSS]]
- [[shortcut usage ratio]]

---
#source/paper
