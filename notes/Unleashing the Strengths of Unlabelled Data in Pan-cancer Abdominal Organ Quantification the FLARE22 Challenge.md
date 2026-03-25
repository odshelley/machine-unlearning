---
aliases:
  - MA2024FLARE22
  - FLARE22
year: 2024
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[medical-image-segmentation]]"
author:
  - "[[Jun Ma]]"
  - "[[Yao Zhang]]"
  - "[[Song Gu]]"
  - "[[Cheng Ge]]"
  - "[[Shihao Ma]]"
  - "[[Adamo Young]]"
  - "[[Bo Wang]]"
project: []
publishedIn: "[[The Lancet Digital Health]]"
citeKey: MA2024FLARE22
url: https://www.semanticscholar.org/paper/aaff68dab0e2cb697bfd54ef2ca9346cfc3197f3
semantic_scholar_id: "aaff68dab0e2cb697bfd54ef2ca9346cfc3197f3"
citation_count: 37
influential_citation_count: 4
tldr: "Presents the FLARE 2022 Challenge, the largest abdominal organ segmentation benchmark (2900 CT scans from 53 medical groups), demonstrating that semi-supervised learning with 50 labelled + 2000 unlabelled images achieves median DSC 90.0% across 13 organs, with strong generalization across North American, European, and Asian cohorts."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Deep learning has shown great potential to automate abdominal organ segmentation and quantification. However, most existing algorithms rely on expert annotations and do not have comprehensive evaluations in real-world multinational settings. To address these limitations, we organised the FLARE 2022 challenge to benchmark fast, low-resource, and accurate abdominal organ segmentation algorithms. We first constructed an intercontinental abdomen CT dataset from more than 50 clinical research groups. We then independently validated that deep learning algorithms achieved a median dice similarity coefficient (DSC) of 90.0% (IQR 87.4-91.3%) by use of 50 labelled images and 2000 unlabelled images, which can substantially reduce manual annotation costs. The best-performing algorithms successfully generalised to holdout external validation sets, achieving a median DSC of 89.4% (85.2-91.3%), 90.0% (84.3-93.0%), and 88.5% (80.9-91.9%) on North American, European, and Asian cohorts, respectively.

## Summary

FLARE22 is the largest and most diverse publicly available abdominal organ segmentation challenge dataset, containing 2900 abdomen CT scans from 53 medical groups across multiple continents, with 13 target organs spanning a wide range of sizes, shapes, and segmentation difficulties. The challenge was designed as a semi-supervised task: participants received only 50 labelled + 2000 unlabelled cases for training, with evaluation on both accuracy (DSC, NSD) and efficiency (runtime, GPU/CPU consumption).

**Relevance to rebuttal:** FLARE22 is dramatically harder than ISIC2018 for multiple reasons:

1. **Multi-class complexity**: 13 simultaneous organ classes vs. ISIC2018's binary segmentation. Organs range from liver (1500+ cm3 volume) to adrenal glands (~5 cm3), creating a 300:1 volume ratio.
2. **3D volumetric task**: Full 3D CT volumes (~725,000 slices total in the dataset) vs. 2D dermoscopy images. Each volume requires consistent segmentation across hundreds of slices.
3. **Organ-specific difficulty hierarchy**: Even SOTA methods show huge performance variance across organs. Best team (aladdin5) achieves DSC 98.6% for liver but only 83.7-94.4% for challenging organs (pancreas, duodenum, esophagus, gallbladder, adrenal glands).
4. **Low inter-organ contrast**: The pancreas, stomach, and duodenum have boundaries that overlap with surrounding organs. Adrenal glands are tiny and low-contrast within surrounding fat.
5. **Semi-supervised setting**: Only 50 labelled training cases -- far fewer than ISIC2018's 2594 labelled images. Forces reliance on unlabelled data.
6. **Cross-domain generalization**: External validation across 3 continents with different CT scanners (Siemens, GE, Philips, Toshiba, etc.), imaging protocols (4 CT phases), and disease types (liver/kidney/pancreas/spleen cancer, sarcomas, ovarian cancer, bladder disease).
7. **Annotation complexity**: 3-stage hierarchical human-in-the-loop annotation pipeline with 5 junior + 2 senior radiologists. Detailed per-organ annotation consensus required.

## Key Contributions

- **[[semi-supervised abdominal organ segmentation]]**: Demonstrated that semi-supervised learning with pseudo-labels can achieve near-fully-supervised performance (average 9.8% DSC improvement from unlabelled data)
- **Largest benchmark**: 2900 CT scans from 53 medical groups, 7 CT scanner manufacturers, 4 CT phases, 6+ cancer types -- dwarfing previous benchmarks (BTCV: 50, CHAOS: 40)
- **Comprehensive evaluation**: First challenge to jointly evaluate accuracy (DSC, NSD) and efficiency (runtime, GPU memory, CPU utilization)
- **Cross-continental generalization**: Independent validation on North American, European, and Asian cohorts showing robust generalization
- **Organ difficulty hierarchy**: Identified that liver/kidney/spleen are easy (DSC >98%), while pancreas/stomach/duodenum/esophagus/adrenal glands/gallbladder remain challenging (DSC 83.7-94.4%)

## Methodology

- **Dataset**: 2100 development (50 labelled + 2000 unlabelled) + 200 internal validation + 600 external validation (200 per continent)
- **Data sources**: 53 medical groups, 22 sources for development, 2-4 sources per validation set
- **Organs**: Liver, right kidney, spleen, pancreas, aorta, IVC, right adrenal gland, left adrenal gland, gallbladder, esophagus, stomach, duodenum, left kidney
- **Annotation**: 3-stage hierarchical pipeline -- (1) annotation consensus by senior radiologist + oncologist + surgeon following RTOG guidelines; (2) human-in-the-loop with 5x cross-validated 3D U-Net pre-annotations refined by juniors, checked by seniors, 7 iterations; (3) error detection with new U-Net models flagging DSC <0.75 images for senior review
- **Evaluation metrics**: DSC, NSD, running time, AUC_GPU, AUC_CPU
- **Ranking**: 5 metrics x 200 cases x 48 algorithms; weighted 50% accuracy + 50% efficiency
- **Platform**: Docker-based evaluation on Ubuntu 20.04, Intel Xeon W-2133, NVIDIA QUADRO RTX5000 (16GB)

## Key Findings

- **Internal validation median DSC**: 91.6% (IQR 87.4-93.4%) for top algorithms
- **Unlabelled data impact**: All top algorithms showed significant improvement with unlabelled data (paired T-test p < 0.05); largest gain 26.8% (team hmi306)
- **Best overall (blackbean, T1)**: Pseudo-labelling with nnU-Net, iterative pseudo-label refinement over 3 rounds with uncertainty filtering
- **Best accuracy (aladdin5, T23)**: Cascaded nnU-Net with ensemble pseudo-labels; DSC 98.6% liver, 98.3% right kidney, 98.2% left kidney, 98.6% spleen
- **Challenging organs**: Pancreas (median DSC ~85-90%), stomach (~87-92%), duodenum (~80-88%), esophagus (~83-90%), adrenal glands (~70-85%), gallbladder (~75-90%)
- **External validation (aladdin5)**: North American 89.3%, European 90.9%, Asian 87.5%
- **Efficiency**: Top 3 teams process 20M+ voxel volumes in <15 seconds, GPU memory <2GB, CPU <30%
- **Demographic fairness**: No significant performance variation across gender, age groups, or CT manufacturers for top algorithms
- **Key architectural trend**: 80% of teams used U-Net variants; 45% plain U-Net, 23% U-Net+ResNet, 12% U-Net+Transformer

## Dataset Characteristics for Rebuttal

| Property | FLARE22 | ISIC2018 |
|----------|---------|----------|
| Modality | Abdomen CT (3D) | Dermoscopy (2D) |
| Images/volumes | 2900 CT volumes (~725K slices) | 2594 images |
| Labelled training | 50 | 2594 |
| Classes | 13 organs | Binary (lesion/background) |
| Dimensionality | 3D volumetric | 2D |
| Size variability | 300:1 (liver vs. adrenal gland) | Moderate |
| FG-BG contrast | Low for many organs (pancreas, stomach) | High (dark vs. light) |
| SOTA DSC (overall) | 90.0% median | >94% |
| SOTA DSC (hard organs) | 83.7-88% (pancreas, duodenum, esophagus) | N/A |
| Domain shift | Multi-center, multi-manufacturer, multi-race | Mostly single-center |
| Annotation effort | 5 juniors + 2 senior radiologists, 7 iterations | Dermatologist-verified |

## Important References

- [[Abdomenct-1k Is abdominal organ segmentation a solved problem]] -- Prior benchmark; FLARE22 is 60x larger
- [[nnU-Net a self-configuring method for deep learning-based biomedical image segmentation]] -- Base architecture for 80% of submissions

## Atomic Notes

- [[semi-supervised abdominal organ segmentation]]
- [[organ segmentation difficulty hierarchy]]
- [[pseudo-label learning for medical imaging]]

---
#source/paper
