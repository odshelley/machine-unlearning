---
aliases:
  - JHA2020KVASIRSEG
year: 2020
hasTopic:
  - "[[segmentation-unlearning]]"
  - "[[medical-image-segmentation]]"
author:
  - "[[Debesh Jha]]"
  - "[[Pia H. Smedsrud]]"
  - "[[Michael A. Riegler]]"
  - "[[Pal Halvorsen]]"
  - "[[Thomas de Lange]]"
  - "[[Dag Johansen]]"
  - "[[Havard D. Johansen]]"
project: []
publishedIn: "[[MMM 2020]]"
citeKey: JHA2020KVASIRSEG
url: https://www.semanticscholar.org/paper/349461d60b4d3d34dc97147e4b9ec2b9bd611be8
pdfPath: "[[Files/segmentation-unlearning/Kvasir-SEG A Segmented Polyp Dataset.pdf]]"
semantic_scholar_id: "349461d60b4d3d34dc97147e4b9ec2b9bd611be8"
citation_count:
influential_citation_count:
tldr: "Presents Kvasir-SEG, an open-access dataset of 1000 gastrointestinal polyp images with expert-verified segmentation masks, establishing baselines with Fuzzy C-mean clustering (Dice 0.239) and ResUNet (Dice 0.788)."
Created: "[[25-03-2026]]"
---

> [!abstract]-
> Pixel-wise image segmentation is a highly demanding task in medical-image analysis. In practice, it is difficult to find annotated medical images with corresponding segmentation masks. In this paper, we present Kvasir-SEG: an open-access dataset of gastrointestinal polyp images and corresponding segmentation masks, manually annotated by a medical doctor and then verified by an experienced gastroenterologist. Moreover, we also generated the bounding boxes of the polyp regions with the help of the segmentation masks. We demonstrate the use of our dataset with a traditional segmentation approach and a modern deep-learning based Convolutional Neural Network (CNN) approach. The dataset will be of value for researchers to reproduce results and compare methods. By adding segmentation masks to the Kvasir dataset, which only provide frame-wise annotations, we enable multimedia and computer vision researchers to contribute to the field of polyp segmentation and automatic analysis of colonoscopy images.

## Summary

Kvasir-SEG is the standard benchmark dataset for gastrointestinal polyp segmentation, containing 1000 polyp images from colonoscopy with pixel-level ground-truth masks verified by an experienced gastroenterologist. It extends the original Kvasir multi-class GI tract dataset (8000 images across 8 classes) with segmentation annotations for the polyp class.

**Relevance to rebuttal:** A reviewer argues that ISIC2018 melanoma segmentation is "relatively easy" and requests experiments on harder datasets. Kvasir-SEG is substantially harder than ISIC2018 for the following reasons:

1. **Foreground-background similarity**: Polyps are mucosal tissue protruding from mucosal lining -- the foreground and background share the same tissue type, color palette (pink/red), and texture. This is fundamentally different from ISIC2018 where melanoma lesions are dark against lighter skin, providing strong chromatic contrast.
2. **Low baseline performance**: The original ResUNet baseline achieves only Dice 0.788 on Kvasir-SEG. Even modern SOTA (HiDiff, 2024) reaches Dice 0.9629. ISIC2018 SOTA methods routinely achieve Dice >0.94 with standard architectures.
3. **Irregular boundaries**: Polyps have highly irregular, ill-defined boundaries that blend into surrounding mucosa, making precise delineation difficult.
4. **Variable polyp size and morphology**: Polyps range from tiny flat lesions (<5% of image area) to large pedunculated growths. The dataset exhibits extreme class imbalance: some masks have very small foreground regions.
5. **Imaging artifacts**: Colonoscopy images contain specular highlights, motion blur, and endoscope position markers (ScopeGuide) that create confounds.
6. **Limited dataset size**: Only 1000 images, versus ISIC2018's 2594 training images with data augmentation.

## Key Contributions

- **[[polyp segmentation challenges]]**: Established the first large-scale open-access polyp segmentation benchmark with expert-verified masks, highlighting the difficulty of polyp delineation in colonoscopy
- **Annotation protocol**: Manual annotation by an engineer and medical doctor, verified by experienced gastroenterologist, using Labelbox; 1-bit binary masks with white foreground/black background
- **Baseline benchmarks**: FCM clustering (Dice 0.239, IoU 0.314) and ResUNet (Dice 0.788, IoU 0.778), demonstrating that even deep learning baselines achieve relatively low performance
- **Open-access dataset**: Available at https://datasets.simula.no/kvasir-seg/

## Methodology

- **Dataset**: 1000 polyp images + binary segmentation masks + bounding boxes (JSON)
- **Image format**: JPEG, variable resolution
- **Annotation**: Manual outlining via Labelbox, reviewed by gastroenterologist; ROI coordinates exported to generate 1-bit masks
- **Baseline 1 -- FCM**: Grayscale conversion, median blur, Median-based Otsu thresholding, dilation, fuzzy c-means clustering
- **Baseline 2 -- ResUNet**: 5 convolutional blocks encoder-decoder, 320x320 input, 80/10/10 train/val/test split, batch size 8, 150 epochs, Nadam optimizer (lr=0.0001), Dice loss, augmentation (flip, crop, scale, rotate, brightness, cutout, erasing)
- **Metrics**: Dice coefficient, mean IoU

## Key Findings

- **FCM**: Dice 0.239, IoU 0.314 -- very poor; color-based features insufficient because polyps and surrounding mucosa share similar color
- **ResUNet (test)**: Dice 0.788, IoU 0.778 -- substantial room for improvement
- **ResUNet (train)**: Dice 0.941, IoU 0.921 -- large train-test gap indicating overfitting/generalization difficulty
- **Comparison with prior work**: Kang et al. achieved IoU 0.661 on colonoscopy; Pozdeev et al. achieved Dice 0.620-0.860 -- all much lower than typical ISIC2018 numbers
- **Key insight**: Color features alone are unreliable for polyp segmentation because polyps and normal mucosa share similar appearances in the GI tract

## Dataset Characteristics for Rebuttal

| Property | Kvasir-SEG | ISIC2018 |
|----------|-----------|----------|
| Modality | Colonoscopy (endoscopic) | Dermoscopy |
| Images | 1000 | 2594 (train) |
| Classes | Binary (polyp/background) | Binary (lesion/background) |
| FG-BG contrast | Very low (same tissue type) | High (dark lesion on lighter skin) |
| Baseline Dice | 0.788 (ResUNet) | >0.90 (U-Net) |
| SOTA Dice | ~0.963 (HiDiff 2024) | >0.94 (multiple methods) |
| Boundary definition | Ill-defined, gradual transition | Relatively well-defined |
| Size variability | Extreme (tiny flat to large pedunculated) | Moderate |
| Imaging artifacts | Specular highlights, motion blur, scope markers | Hair, ruler marks, vignetting |

## Important References

- [[HiDiff Hybrid Diffusion Framework for Medical Image Segmentation]] -- Achieves SOTA Dice 0.9629 on Kvasir-SEG using discriminative-diffusion pipeline
- [[Polyp-PVT Polyp Segmentation with Pyramid Vision Transformers]] -- Representative polyp segmentation method

## Atomic Notes

- [[polyp segmentation challenges]]
- [[foreground-background similarity in medical imaging]]

---
#source/paper
