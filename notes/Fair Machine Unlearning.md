---
aliases:
  - OESTERLING2024
  - "Fair Machine Unlearning"
year: 2023
hasTopic:
  - "[[fairness-unlearning]]"
  - "[[machine-unlearning]]"
author:
  - "[[Alex Oesterling]]"
  - "[[Jiaqi Ma]]"
  - "[[Flavio P. Calmon]]"
  - "[[Himabindu Lakkaraju]]"
project: []
publishedIn: "[[AISTATS]]"
citeKey: OESTERLING2024
url: https://arxiv.org/abs/2307.14754
semantic_scholar_id: ""
citation_count: 0
influential_citation_count: 0
tldr: "Demonstrates that most efficient unlearning methods cannot accommodate fairness interventions, and proposes the first fair machine unlearning method that provably unlearns data while maintaining fairness performance."
Created: "[[22-03-2026]]"
---

> [!abstract]-
> The Right to be Forgotten is a core principle outlined by regulatory frameworks such as the EU's General Data Protection Regulation (GDPR). This principle allows individuals to request that their personal data be deleted from deployed machine learning models. While "forgetting" can be naively achieved by retraining on the remaining dataset, it is computationally expensive. Several machine unlearning methods have been proposed as efficient alternatives to retraining. These methods aim to approximate the predictive performance of retraining, but fail to consider how unlearning impacts other properties critical to real-world applications such as fairness. In this work, we demonstrate that most efficient unlearning methods cannot accommodate popular fairness interventions, and we propose the first fair machine unlearning method that can efficiently unlearn data instances from a fair objective.

## Summary
This paper identifies a fundamental incompatibility between existing certified unlearning methods and fairness-constrained objectives. Standard unlearning methods (Newton-step, influence functions, SISA) require the loss to decompose as a sum of per-sample losses, but fairness regularizers involve pairwise or group comparisons between samples, creating entangled influences that break this decomposition.

The authors propose the first "fair unlearning" method by: (1) using a convex fairness regularizer based on Equalized Odds that penalizes pairwise differences in logits across subgroups, (2) deriving a modified Newton-step unlearning update that accounts for the cross-sample interactions in the fairness term, and (3) proving both $(\varepsilon, \delta)$-statistical indistinguishability and bounded AEOD change for the unlearned model. The method achieves $O(kn + k^2)$ runtime, significantly faster than retraining.

## Key Contributions
- Formalizes the problem of fair machine unlearning: training fairly and unlearning fairly simultaneously
- Proves that existing Newton/Hessian-based unlearning methods are incompatible with fairness regularizers due to non-decomposable objectives
- Proposes the first unlearning algorithm for fairness-constrained convex objectives with certified guarantees
- Proves that AEOD of the unlearned model is bounded relative to the retrained model (Theorem 2)
- Establishes a Pareto frontier between accuracy, fairness ($\gamma$), and unlearning ($\sigma$)

## Methodology
The full fair loss is $L(\theta, D) = L_{\text{BCE}}(\theta, D) + \gamma \cdot L_{\text{fair}}(\theta, D)$, where $L_{\text{fair}}$ penalizes the squared difference in logits between subgroups with the same label. The unlearning update is $\theta_{D'}^{-} = \theta^*_D + H^{-1}_{\theta^*_D} \Delta$, where $\Delta$ accounts for both the ERM gradient and the fairness regularizer's cross-sample terms. [[Gaussian noise perturbation]] is added during training ($b^T \theta$ term) to achieve [[statistical indistinguishability]]. The gradient residual bound from Theorem 1 feeds into the certified removal framework of [[Certified Data Removal from Machine Learning Models|Guo et al. (2020)]].

## Key Findings
- Newton, PRU, and SISA baselines trained with BCE loss cannot maintain fairness when unlearning
- The fair unlearning method closely approximates retraining with fair loss across COMPAS, Adult, and HSLS datasets
- Worst-case scenarios arise when deletion requests come disproportionately from minority subgroups
- Even removing a small proportion of data can destroy fairness when subgroup distributions are imbalanced
- Runtime is $O(kn + k^2)$ vs $O(n)$ for retraining, giving 2-20x speedup

## Important References
1. [[Certified Data Removal from Machine Learning Models]] — Guo et al. (2020), Newton-step certified removal framework
2. [[Approximate Data Deletion from Machine Learning Models]] — Izzo et al. (2021), projective residual update
3. [[Equality of Opportunity in Supervised Learning]] — Hardt et al. (2016), equalized odds definition

## Atomic Notes
- [[fair unlearning]]
- [[statistical indistinguishability]]
- [[equalized odds]]
- [[convex fairness regularizer]]

---
#source/paper
