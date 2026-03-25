---
aliases:
  - unlearning Pareto frontier
  - forget-retain tradeoff
hasTopic:
  - "[[machine-unlearning]]"
  - "[[segmentation-unlearning]]"
isA:
  - "[[evaluation framework]]"
Created: "[[25-03-2026]]"
---

The **forget quality vs. model utility tradeoff** is the fundamental evaluation axis for machine unlearning methods. An ideal unlearning method should:

1. **Maximize forget quality**: The unlearned model's behavior on the forget set should be statistically indistinguishable from a model that was never trained on that data
2. **Preserve model utility**: Performance on the retain set and general tasks should remain unchanged

## Metrics (TOFU benchmark)

- **Forget Quality**: KS test p-value comparing distributions of unlearned vs. retrained model on forget set. p-value > 0.05 indicates meaningful forgetting
- **Model Utility**: Aggregate of retain set performance + real-world knowledge (ROUGE-recall, normalized probability, truth ratio)
- **Forget Distance / Retain Distance**: KL divergence between retrained and unlearned models on forget/retain sets

## Key Findings

- [[Negative Preference Optimization From Catastrophic Collapse to Effective Unlearning|Zhang et al. 2024]]: NPO+RT achieves the best Pareto frontier. GA-based methods either fail to unlearn (low forget quality) or collapse (low utility). No GA-based method achieves forget quality > 0.05 on Forget10.
- [[Model Collapse Is Not a Bug but a Feature in Machine Unlearning for LLMs|Scholten et al. 2025]]: PMC significantly expands the Pareto front beyond NPO/DPO across Phi-1.5, Llama-3.2-3B, and Gemma-3-12b-it.
- **A larger Forget KL is NOT better**: Moderate, stabilized Forget KL (as achieved by NPO) is preferable to explosive Forget KL (GA), as it ensures fluent outputs with reasonable linguistic structure.

---
#concept
