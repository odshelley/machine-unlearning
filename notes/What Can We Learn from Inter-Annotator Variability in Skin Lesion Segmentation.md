---
aliases:
  - ABHISHEK2025
  - "IMA++"
year: 2025
hasTopic:
  - "[[segmentation-unlearning]]"
author:
  - "[[Kumar Abhishek]]"
  - "[[Jeremy Kawahara]]"
  - "[[Ghassan Hamarneh]]"
project: []
publishedIn: "[[MICCAI]]"
citeKey: ABHISHEK2025
url: https://www.semanticscholar.org/paper/27eae8552a682862951af9a4094da7d94dbe57ef
pdfPath: "[[Files/segmentation-unlearning/What Can We Learn from Inter-Annotator Variability in Skin Lesion Segmentation.pdf]]"
semantic_scholar_id: "27eae8552a682862951af9a4094da7d94dbe57ef"
citation_count: 1
influential_citation_count: 0
tldr: "Curates IMA++, the largest multi-annotator skin lesion segmentation dataset (2394 images, 5111 masks, 15 annotators), finds statistically significant association between inter-annotator agreement and malignancy, and shows multi-task learning with IAA as auxiliary task improves diagnosis by 4.2%."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Medical image segmentation exhibits intra- and inter-annotator variability due to ambiguous object boundaries, annotator preferences, expertise, and tools, among other factors. Lesions with ambiguous boundaries, e.g., spiculated or infiltrative nodules, or irregular borders per the ABCD rule, are particularly prone to disagreement and are often associated with malignancy. In this work, we curate IMA++, the largest multi-annotator skin lesion segmentation dataset, on which we conduct an in-depth study of variability due to annotator, malignancy, tool, and skill factors. We find a statistically significant (p<0.001) association between inter-annotator agreement (IAA), measured using Dice, and the malignancy of skin lesions. We further show that IAA can be accurately predicted directly from dermoscopic images, achieving a mean absolute error of 0.108. Finally, we leverage this association by utilizing IAA as a "soft" clinical feature within a multi-task learning objective, yielding a 4.2% improvement in balanced accuracy averaged across multiple model architectures and across IMA++ and four public dermoscopic datasets.

## Summary

This paper curates IMA++ (ISIC MultiAnnot++), the largest publicly available multi-annotator skin lesion segmentation dataset, comprising 2,394 dermoscopic images segmented by 15 unique annotators into 5,111 total masks. Each mask includes metadata on annotation tool (manual polygon, semi-automated flood-fill, fully-automated + reviewed) and annotator skill level (expert vs. novice).

The key finding is a statistically significant association (p < 0.001) between inter-annotator agreement (IAA) and lesion malignancy: benign lesions exhibit systematically higher agreement (Dice 0.791 ± 0.215) than malignant lesions (0.753 ± 0.207). This is confirmed via first-order stochastic dominance testing and Mann-Whitney U tests. The authors then show IAA can be predicted directly from images (MAE 0.108) and used as an auxiliary multi-task learning objective, improving diagnostic balanced accuracy by 4.2%.

## Key Contributions

- **IMA++ dataset**: Largest multi-annotator SLS dataset (2394 images, 5111 masks, 15 annotators, tool/skill metadata)
- **IAA-malignancy association**: First formal demonstration that annotation disagreement is significantly associated with lesion malignancy (p < 0.001)
- **Image-based IAA prediction**: 13 architectures evaluated; ResNet-18 achieves best MAE of 0.108
- **Multi-task diagnosis improvement**: Using IAA as auxiliary regression task improves balanced accuracy by 4.2% across architectures and datasets

## Methodology

1. **Dataset curation**: Assembled from ISIC Archive; 2130 images with 2 masks, 209 with 3, 51 with 4, 4 with 5
2. **IAA analysis**: Pairwise Dice computed for all annotation pairs per image; first-order stochastic dominance testing between benign/malignant IAA distributions
3. **IAA prediction**: Backbone + regression head (Linear(256) → BN → ReLU → Dropout → Linear(1)), trained with Smooth-L1 loss
4. **Multi-task learning**: Shared backbone with diagnosis (classification) and IAA (regression) heads, weighted loss $\alpha \mathcal{L}_D + (1-\alpha) \mathcal{L}_R$

## Key Findings

- Benign lesions have significantly higher IAA than malignant (p < 0.001 via FOSD)
- Intra-annotator agreement > inter-annotator agreement (Cohen's d = 2.714)
- Same tool and same skill level yield higher agreement
- Multi-task models ($\alpha \geq 0.5$) consistently outperform diagnosis-only models across all architectures
- $\alpha = 0.9$ yields best overall performance, suggesting IAA provides complementary information
- Generalizes to 4 external datasets (PH2, derm7pt, ISIC 2018, ISIC 2019)

## Important References

1. [[Debiasing Skin Lesion Datasets and Models Not So Fast]] — Documents artefact biases in dermoscopy datasets that drive annotation variability
2. [[ISIC 2019 Challenge Dataset]] — Benchmark dataset used for external validation
3. [[Stochastic Dominance Testing]] — Statistical framework for comparing IAA distributions

## Atomic Notes

- [[inter-annotator agreement in dermoscopy]]
- [[IMA++ dataset]]

---
#source/paper
