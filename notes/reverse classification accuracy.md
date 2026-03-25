---
aliases:
  - "RCA"
  - "reverse classification accuracy"
hasTopic:
  - "[[segmentation-unlearning]]"
isA:
  - "[[segmentation quality assessment]]"
Created: "[[25-03-2026]]"
---
Reverse classification accuracy (RCA) is a method for predicting segmentation performance in the absence of ground truth, proposed by Valindria et al. (2017). It trains classifiers on the auto-generated segmentation masks (as pseudo ground truth) and evaluates how well they can classify the original training images, using the reverse accuracy as a proxy for segmentation quality.

Referenced in [[A Fine-Grain Error Map Prediction and Segmentation Quality Assessment Framework|Zhang & Chung (2019)]] as a prior quality assessment method. Key limitations include:
- High computational cost (requires training classifiers per test case)
- Provides only per-case quality scores, not pixel-wise error maps
- Cannot be used to correct or refine segmentation masks

---
#concept
