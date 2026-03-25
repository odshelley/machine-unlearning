---
aliases:
  - LiSSA
  - Linear time Stochastic Second-order Algorithm
Created: "[[22-03-2026]]"
---

LiSSA (Linear time Stochastic Second-order Algorithm) is a computationally efficient method for approximating the inverse Hessian matrix, adopted in [[Towards Certified Unlearning for Deep Neural Networks|ZHANGB2024]] to make [[machine-unlearning|certified unlearning]] practical for deep neural networks.

In certified unlearning, the Newton update requires computing $(H_{w^*} + \lambda I)^{-1} \nabla L(w^*, D_r)$, where $H$ is the Hessian of the loss and $\lambda$ is the [[local convex approximation for certified unlearning|local convex approximation]] parameter. Direct computation of the inverse Hessian has complexity $O(np^2 + p^3)$, which is prohibitive for large networks with $p$ parameters and $n$ training samples.

LiSSA approximates the inverse Hessian through a stochastic recursive procedure. Given $s$ i.i.d. samples $\{H_{1,\lambda}, \ldots, H_{s,\lambda}\}$ of the regularized Hessian matrix, the approximation is computed iteratively:

$$\tilde{H}_{0,\lambda}^{-1} = I$$

$$\tilde{H}_{t,\lambda}^{-1} = I + (I - H_{t,\lambda}/\mathcal{H}) \cdot \tilde{H}_{t-1,\lambda}^{-1}$$

where $\mathcal{H}$ is an upper bound on the Hessian norm. The key theoretical guarantee (Proposition 3.5 in ZHANGB2024) is that $\tilde{H}_{s,\lambda}^{-1} / \mathcal{H}$ is an asymptotic unbiased estimator of $(H_{w^*} + \lambda I)^{-1}$, since the expectation $\mathbb{E}[\tilde{H}_{\infty,\lambda}^{-1}/\mathcal{H}] = \mathbb{E}[(H_{w^*} + \lambda I)^{-1}]$.

Using the Hessian-vector product technique, the approximation $\tilde{H}_{s,\lambda}^{-1} \nabla L(w^*, D_u)$ can be computed with complexity $O(sp^2)$, independent of the full dataset size $n$. The gradient computation is also made efficient by leveraging the property that $\nabla L(w^*, D_r) = -n_u/(n - n_u) \cdot \nabla L(w^*, D_u)$, reducing complexity from $O(np)$ to $O(n_u \cdot p)$ when the unlearned set is much smaller than the full dataset.

In experiments on MNIST with MLP, LiSSA achieves a 470x speedup compared to computing the exact inverse Hessian while maintaining the same certified unlearning guarantees.

---
#concept/method
