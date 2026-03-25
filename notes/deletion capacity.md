---
aliases:
  - "unlearning capacity"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[complexity measure]]"
Created: "[[22-03-2026]]"
---
Deletion capacity is a formal quantity introduced in [[Remember What You Want to Forget Algorithms for Machine Unlearning|Sekhari et al. (2021)]] that measures the maximum number of training samples that can be unlearned from a model while still maintaining a bounded excess population risk (test loss). It serves as the primary metric for comparing the efficiency of unlearning algorithms.

Formally, for a pair of learning algorithm $A$ and unlearning algorithm $\bar{A}$ that are $(\epsilon, \delta)$-unlearning, the deletion capacity $m_{\epsilon,\delta}^{A,\bar{A}}(d, n)$ is defined as:

$$m_{\epsilon,\delta}^{A,\bar{A}}(d, n) := \max\{ m \mid \mathbb{E}[\max_{U \subset S, |U| \leq m} F(\bar{A}(U, A(S), T(S)))] - F^* \leq 0.01 \}$$

where $F$ is the population risk and $F^*$ is the optimal population risk. The expectation is over the random draw of dataset $S$ and any randomness in the algorithms. The constant $0.01$ is arbitrary and can be replaced by any small $\gamma > 0$.

Deletion capacity depends critically on the problem dimension $d$, the dataset size $n$, and the properties of the loss function. The key results from Sekhari et al. establish the following landscape:

## Key Details

- **Upper bound (Theorem 1)**: For strongly convex losses, even with access to all remaining samples $S \setminus U$, the deletion capacity is at most $O(cn)$ for some constant $c < 1$, demonstrating inherent limits
- **DP baseline (Lemma 1)**: Any differentially private learning algorithm provides deletion capacity of at least $\Omega(n \cdot \epsilon / \sqrt{d \cdot \log(e^\epsilon / \delta)})$, i.e., $O(n / \sqrt{d})$
- **Unlearning algorithms (Theorem 2)**: For convex losses, the Newton-step unlearning algorithm achieves deletion capacity of at least $c \cdot n \cdot \sqrt{\epsilon} / (d \cdot \log(1/\delta))^{1/4}$, i.e., $O(n / d^{1/4})$
- **Separation from DP**: The multiplicative gap of $\Theta(d^{1/4})$ between unlearning and DP demonstrates that algorithms aware of which points are being deleted can fundamentally outperform privacy-based approaches
- The deletion capacity concept implicitly captures a three-way trade-off between: number of deletions, generalization performance, and computational/storage costs
- This concept has been referenced in subsequent theoretical work on machine unlearning bounds, including Huang and Canonne (2023)

---
#concept
