---
aliases:
  - "PRU"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[approximate unlearning]]"
Created: "[[22-03-2026]]"
---
The projective residual update (PRU) is an approximate data deletion method that projects the exact parameter update vector onto the subspace spanned by the deleted data points. It achieves $O(k^2d)$ computational cost — linear in the feature dimension $d$ and independent of dataset size $n$ — making it the most efficient deletion method for high-dimensional data with small deletion batches.

The key insight is that the exact update $\theta^{\\k} - \theta^{full}$ lies primarily in the span of the deleted points' features $\{x_1, \ldots, x_k\}$, so projecting any gradient-based update onto this subspace captures the most relevant information. The method computes leave-k-out predictions using the hat matrix without computing the LKO model parameters explicitly.

## Algorithm
1. Compute LKO predictions: $\hat{y}'_1, \ldots, \hat{y}'_k \leftarrow$ LKO$(X, Y, H, \theta^{full}, k)$
2. Compute pseudoinverse: $S^{-1} \leftarrow$ PseudoInverse$(\sum x_i x_i^T)$
3. Compute projected gradient: $\nabla L \leftarrow \sum(\theta^{full^T}x_i - \hat{y}'_i)x_i$
4. Return $\theta^{res} = \theta^{full} -$ FastMult$(S^{-1}, \nabla L)$

## Key Properties
- **Optimality**: Achieves maximum improvement in $\text{span}(x_1,\ldots,x_k)$ among all gradient-based updates (Corollary 3)
- **Cost comparison**: $O(k^2d)$ vs $O(kd^2)$ for Newton, $O(d^2)$ for influence functions
- **Outlier advantage**: PRU outperforms influence for large outlier deletions because the exact update approaches a finite limit while influence diverges
- **Sparse data advantage**: In sparse regimes, deleted points' span is more likely to contain the standard basis, enabling complete removal of sensitive features
- **FIT metric**: PRU excels on the Feature Injection Test, completely removing injected sensitive features for large $k$

---
#method
