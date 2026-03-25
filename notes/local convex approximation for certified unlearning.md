---
aliases: []
Created: "[[22-03-2026]]"
---
A technique for extending [[certified pixel-level unlearning|certified unlearning]] from convex to nonconvex objectives in deep neural networks. The core idea is to add an $\ell_2$ regularization term ($\lambda \cdot \|\mathbf{w}\|_2^2 / 2$) to the loss function when computing the Hessian, effectively replacing the (possibly indefinite) Hessian $H_{\mathbf{w}^*}$ with $(H_{\mathbf{w}^*} + \lambda \cdot I)$. This ensures the regularized Hessian is positive definite even when the original loss landscape is nonconvex, enabling the Newton update step used in certified unlearning to produce a well-defined approximation of the retrained model.

The key result (Theorem 3.4 in [[Towards Certified Unlearning for Deep Neural Networks|ZHANGB2024]]) shows that under Lipschitz gradient ($L$) and Lipschitz Hessian ($M$) assumptions, the approximation error is bounded by:

$$\|\tilde{\mathbf{w}} - \tilde{\mathbf{w}}^*\|_2 \leq \frac{2C(MC + \lambda)}{(\lambda + \lambda_{\min})}$$

where $C$ is the weight norm constraint, $\lambda_{\min}$ is the smallest eigenvalue of the Hessian, and $\lambda > \|H_{\mathbf{w}^*}\|_2$ ensures positive definiteness. The $\lambda$ parameter controls a tradeoff: larger $\lambda$ makes the Hessian more well-conditioned (tighter error bound) but introduces more bias from the regularization. In practice, increasing $\lambda$ reduces the approximation error bound and slightly reduces real approximation error, as verified empirically on CIFAR-10 with AllCNN (Table 3 in ZHANGB2024).

This technique is combined with a [[LiSSA for inverse Hessian approximation|weight norm constraint]] $\|\mathbf{w}\|_2 \leq C$ during training (via projected gradient descent) to make the error bound independent of the unlearned set size. Together, these two modifications make the [[machine-unlearning|certified unlearning]] framework applicable to DNNs without requiring convexity of the loss function.

---
#concept
