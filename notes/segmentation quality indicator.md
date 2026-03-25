---
aliases:
  - "quality indicator"
  - "QI"
  - "segmentation QI"
hasTopic:
  - "[[segmentation-unlearning]]"
isA:
  - "[[segmentation quality assessment]]"
Created: "[[25-03-2026]]"
---
The segmentation quality indicator (QI) is a scalar metric derived from a predicted [[error map prediction|error map]] to approximate the overall segmentation accuracy of a mask without access to ground truth. Introduced in [[A Fine-Grain Error Map Prediction and Segmentation Quality Assessment Framework|Zhang & Chung (2019)]].

$$QI = 1 - \frac{1}{|\Omega|} \sum_{i \in \Omega} \hat{\mathcal{E}}(i)$$

where $\hat{\mathcal{E}}$ is the predicted binary error map and $\Omega$ is the image domain. Since the mean of the true error map equals $(1 - \text{Accuracy})$, the QI directly estimates segmentation accuracy.

On the MMWHS dataset: PCC(QI, Acc) = 0.972, MAE(QI, Acc) = 0.0048, PCC(QI, DSC) = 0.856.

## Limitations

- Provides an image-level scalar only; does not indicate *what* the correct label should be
- High correlation with accuracy does not imply the underlying pixel-wise error map is precise (overall Dice of error map prediction is only 0.626)
- Cannot be used to refine or correct the segmentation -- purely a quality estimation metric

---
#concept
