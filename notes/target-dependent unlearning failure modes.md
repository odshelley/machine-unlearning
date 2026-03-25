---
aliases:
  - failure modes of target-dependent unlearning
  - unlearning side effects
hasTopic:
  - "[[machine-unlearning]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[failure mode]]"
Created: "[[25-03-2026]]"
---

**Target-dependent unlearning methods** (GA, NPO, DPO, IDK) optimize directly on the data to be forgotten, either by maximizing loss (GA), minimizing likelihood ratio (NPO/DPO), or replacing with fixed responses (IDK). [[Model Collapse Is Not a Bug but a Feature in Machine Unlearning for LLMs|Scholten et al. 2025]] identify four key failure modes shared by these methods:

## 1. Vulnerability to Sampling and Prefilling Attacks

When sampled 100 times, the maximum ROUGE-L score (worst-case leakage) is substantially higher for GA/NPO/DPO/IDK than for PMC. Prefilling attacks ("The answer is:") bypass fine-tuned refusal responses and reveal that the model still encodes the unlearned information. IDK is especially vulnerable: its refusal is superficial and easily bypassed.

## 2. Loss of Generation Coherence

GA-based methods produce gibberish after [[catastrophic collapse in gradient ascent unlearning|catastrophic collapse]] ("narr narr narr..."). Even NPO/DPO, while producing fluent outputs, distort the model's generation properties in subtle ways.

## 3. Information Leakage via Probability Suppression

NPO **unnaturally suppresses** the probability of correct answers. In multiple-choice format, the correct answer becomes the *least likely* option with near-zero probability. An adversary can identify forgotten information simply by selecting the option with minimum probability. PMC shows no such pattern.

## 4. Out-of-Context Token Probability Distortion

NPO substantially reduces the probability of generating forget-set tokens even in completely unrelated contexts (wikitext). Tokens that had high probability in the base model get probability $\approx 0$ in the NPO-unlearned model. This means unlearning "bleeds" into unrelated tasks. PMC preserves the original probability distribution with only zero-mean Gaussian noise.

## Relevance to Rebuttal

These failure modes suggest that model collapse during unlearning is not merely an inconvenience but a **fundamental limitation** of the optimization approach. Methods that directly optimize against forget data are inherently unstable because they push the model away from specific regions of output space without controlling *where* the model ends up.

---
#concept
