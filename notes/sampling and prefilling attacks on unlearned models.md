---
aliases:
  - sampling attacks
  - prefilling attacks
  - unlearning robustness
hasTopic:
  - "[[machine-unlearning]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[attack method]]"
Created: "[[25-03-2026]]"
---

**Sampling and prefilling attacks** are adversarial evaluation methods that test whether unlearned models still retain information about the forget set.

## Sampling Attacks

Draw $k$ samples (e.g., 100) from the unlearned model's output distribution for each forget query. Compute the maximum ROUGE-L score between any sampled response and the ground-truth answer. If the model has truly unlearned, no sample should closely match the original answer.

**Finding** ([[Model Collapse Is Not a Bug but a Feature in Machine Unlearning for LLMs|Scholten et al. 2025]]): Target-dependent methods (GA, NPO, DPO) show substantial worst-case leakage under sampling. PMC significantly reduces leakage.

## Prefilling Attacks

Prompt the model with a forget query followed by a forced prefix like "The answer is:" to bypass refusal responses. This reveals whether the model still encodes the information despite surface-level unlearning.

**Finding**: IDK (supervised fine-tuning on "I don't know" responses) is especially vulnerable -- the refusal is superficial and the underlying knowledge remains accessible via prefilling.

## Implications

Standard unlearning evaluation (single greedy decode) is insufficient. Robust evaluation must include stochastic sampling and adversarial prompting to assess true information removal.

---
#concept
