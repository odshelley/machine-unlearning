---
aliases:
  - ZHANG2019
  - "Error Map Prediction for WHS"
year: 2019
hasTopic:
  - "[[segmentation-unlearning]]"
author:
  - "[[Rongzhao Zhang]]"
  - "[[Albert C.S. Chung]]"
project: []
publishedIn: "[[MICCAI]]"
citeKey: ZHANG2019
url: "https://www.semanticscholar.org/paper/49c56b9e05f1e45efa396874250e03d8e9aaac13"
semantic_scholar_id: "49c56b9e05f1e45efa396874250e03d8e9aaac13"
citation_count: 12
influential_citation_count: 1
tldr: "Proposes a unified DL framework for pixel-wise error map prediction and per-case segmentation quality assessment; trains a second network to predict the binary residual (XOR) between a segmentation mask and ground truth, achieving 0.626 Dice on error maps and PCC 0.972 between predicted quality and true accuracy on the MMWHS dataset."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> When introducing advanced image computing algorithms, e.g., whole-heart segmentation, into clinical practice, a common suspicion is how reliable the automatically computed results are. In fact, it is important to find out the failure cases and identify the misclassified pixels so that they can be excluded or corrected for the subsequent analysis or diagnosis. However, it is not a trivial problem to predict the errors in a segmentation mask when ground truth (usually annotated by experts) is absent. In this work, we attempt to address the pixel-wise error map prediction problem and the per-case mask quality assessment problem using a unified deep learning (DL) framework. Specifically, we first formalize an error map prediction problem, then we convert it to a segmentation problem and build a DL network to tackle it. We also derive a quality indicator (QI) from a predicted error map to measure the overall quality of a segmentation mask. To evaluate the proposed framework, we perform extensive experiments on a public whole-heart segmentation dataset, i.e., MICCAI 2017 MMWHS. By 5-fold cross validation, we obtain an overall Dice score of 0.626 for the error map prediction task, and observe a high Pearson correlation coefficient (PCC) of 0.972 between QI and the actual segmentation accuracy (Acc), as well as a low mean absolute error (MAE) of 0.0048 between them, which evidences the efficacy of our method in both error map prediction and quality assessment.

## Summary

This paper formalises the problem of predicting pixel-wise error maps for segmentation masks when ground truth is unavailable at test time. The core idea is to train a second "error map predictor" network that takes as input the original image concatenated with a one-hot-coded segmentation mask and outputs a binary map indicating which pixels are likely misclassified. The error map $\mathcal{E}(i) = \mathbb{1}[S(i) \neq GT(i)]$ is the XOR between the predicted segmentation and the true labels -- effectively the residual between coarse and fine annotations. A scalar quality indicator (QI) is derived by averaging the predicted error map.

The framework is evaluated on MICCAI 2017 MMWHS (20 MRI scans, 7 foreground classes) using VoxResNet as both the segmentor and the error predictor architecture, with 5-fold cross validation. Diverse training masks are generated from 2D and 3D VoxResNet variants plus their deep supervision side outputs (10 masks per scan).

**Rebuttal relevance**: This is exactly the type of "error-prediction model" baseline a reviewer might suggest -- a network that learns to predict the residual between fine and coarse labels. Understanding its limitations is critical for arguing that [[unlearning isomorphism]]-based mask refinement is a fundamentally different (and superior) approach.

## Key Contributions

- **Formal definition of error map prediction**: Defines $\mathcal{E}(i) = \mathbb{1}[S(i) \neq GT(i)]$ and converts it to a binary segmentation problem with cross-entropy + Dice loss
- **Unified quality assessment**: Derives a per-case quality indicator (QI) by averaging the predicted binary error map, yielding PCC = 0.972 with true segmentation accuracy
- **Diverse mask generation strategy**: Uses 2D/3D VoxResNet with deep supervision side outputs to generate 10 diverse segmentation masks per training scan, providing varied error patterns for the predictor to learn from
- **First pixel-wise quality assessment for medical images**: Claims to be the first method addressing segmentation quality in a pixel-wise manner for medical images

## Methodology

1. **Mask generation**: Train two segmentor models (3D VoxResNet + 2D VoxResNet) on training data; collect all final and side outputs to form a diverse set of segmentation masks $\{S_i^k\}_{i,k}$ with $m = 2 \times (4+1) = 10$ masks per scan
2. **Error map computation**: For each mask-GT pair, compute $\mathcal{E}(S_i^k, GT_i) = \text{XOR}(S_i^k, GT_i)$
3. **Error map predictor**: Train a VoxResNet model that takes $[I; \text{one-hot}(S)]$ as input and outputs a probabilistic error map; threshold to obtain binary predictions
4. **Quality indicator**: $QI = 1 - \text{mean}(\hat{\mathcal{E}})$, approximating the true segmentation accuracy
5. **Loss**: Cross-entropy + binary Dice loss (error pixels as positive class)
6. **Dataset**: MICCAI 2017 MMWHS, 20 MRI scans, 7 foreground classes, $2 \times 2 \times 2$ mm isotropic, volumes of ~$120 \times 120 \times 90$

## Key Findings

- Overall error map prediction Dice of 0.626 (0.592 including GT masks)
- Predictor performs worse on high-quality masks (thin boundary errors are harder to detect) and better on low-quality masks (large error regions are easier to identify)
- Achieves near-perfect quality assessment: PCC(QI, Acc) = 0.972, MAE(QI, Acc) = 0.0048
- PCC(QI, DSC) = 0.856 -- strong but lower correlation with Dice score
- On GT masks, the predictor achieves accuracy of 0.9967, correctly identifying them as high-quality

### Limitations for rebuttal context

- **Requires ground truth for training**: The error map predictor must be trained on $(S, GT, \mathcal{E})$ triples -- it learns a supervised mapping from (image, mask) to error. This is fundamentally a **post-hoc quality estimation** tool, not a mask refinement method.
- **Does not modify the segmentation model**: The predictor is a separate network that assesses errors but does not change the segmentor's weights or decision boundaries. It cannot remove shortcut dependence.
- **Binary error detection, not correction**: The output is a binary "error/correct" map; it does not predict what the correct label should be. Additional steps would be needed to actually refine the mask.
- **Modest pixel-level Dice (0.626)**: While QI correlation is high, the actual error localisation is imprecise -- many error pixels are missed or hallucinated.
- **Small scale evaluation**: Only 20 MRI scans with 5-fold CV; unclear how it generalises to other modalities or larger datasets.
- **Cannot provide certified guarantees**: Unlike [[certified pixel-level unlearning]], error prediction offers no formal bound on shortcut reduction or information leakage.

## Important References

1. Chen et al. (2018) -- VoxResNet: Deep voxelwise residual networks for brain segmentation from 3D MR images (backbone architecture)
2. [[Reverse Classification Accuracy]] (Valindria et al., 2017) -- Prior quality assessment method using reverse classification; high computational cost, no pixel-wise prediction
3. Robinson et al. (2017) -- Automatic quality control of cardiac MRI segmentation; DL-based Dice regression but image-level only

## Atomic Notes

- [[error map prediction]]
- [[segmentation quality indicator]]
- [[reverse classification accuracy]]
- [[segmentation quality assessment]]

---
#source/paper
