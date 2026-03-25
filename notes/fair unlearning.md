---
aliases:
  - "fairness-aware unlearning"
  - "fair machine unlearning"
hasTopic:
  - "[[fairness-unlearning]]"
  - "[[machine-unlearning]]"
isA:
  - "[[approximate unlearning]]"
Created: "[[22-03-2026]]"
---
Fair unlearning is the problem of efficiently removing training data from a model while simultaneously maintaining or improving fairness guarantees. It addresses the intersection of two regulatory requirements: the right to be forgotten (data deletion) and protection against algorithmic discrimination.

The key challenge is that standard certified unlearning methods (Newton step, influence functions) require the loss function to decompose as a sum of independent per-sample terms: $L(\theta) = \frac{1}{n} \sum \ell(\theta, x_i)$. However, fairness objectives involve comparisons between samples from different demographic groups, creating cross-sample dependencies that break this decomposition. For example, the Equalized Odds regularizer $L_{\text{fair}}$ involves pairwise differences between logits of samples from groups $G_a$ and $G_b$, making each sample's influence entangled with all samples in the opposite group.

## Key Details
- **Incompatibility**: Existing unlearning methods (Guo et al., Neel et al., Izzo et al.) cannot handle non-decomposable fairness losses
- **Fair loss**: $L(\theta, D) = L_{\text{BCE}}(\theta, D) + \gamma \cdot L_{\text{fair}}(\theta, D)$, where $L_{\text{fair}}$ penalizes group disparity
- **Modified Newton step**: $\Delta$ includes terms from both ERM gradient and fairness gradient, accounting for cross-sample interactions via the Cartesian product set $N = G_a \times G_b \times G_a \times G_b$
- **Fairness guarantee**: $\text{AEOD}(\theta^-_{D'}) \leq \text{AEOD}(\theta^*_{D'}) + c(1 - f(\kappa))$, where $\kappa = \|\theta^*_{D'} - \theta^-_{D'}\|_2 \to 0$ as $n \to \infty$
- **Pareto frontier**: Accuracy, fairness ($\gamma$), and unlearning strength ($\sigma$) form a three-way trade-off
- **Worst case**: Deletion requests concentrated in minority subgroups can destroy fairness even at small deletion rates

---
#concept
