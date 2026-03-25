---
aliases: []
Created: "[[22-03-2026]]"
---
Sequential certified unlearning addresses the practical scenario where multiple users send data removal requests at different time points, and each unlearning step must build upon the previously unlearned model rather than the original trained model. This is important because real-world deployments of [[machine-unlearning]] must handle successive deletion requests without full retraining after each one.

In [[Towards Certified Unlearning for Deep Neural Networks|ZHANGB2024]], sequential certified unlearning is formalized in Algorithm 2. For the $k$-th unlearning request with unlearned set $D_{u_k}$, the retrained model is estimated as:

$$\tilde{w}_k = \tilde{w}_{k-1} - \frac{1}{H} \cdot \tilde{H}_{s,\lambda,k-1}^{-1} \cdot \nabla_L(\tilde{w}_{k-1}, D_{r_k})$$

where each step uses the previously unlearned model $\tilde{w}_{k-1}$ as the starting point and the LiSSA-approximated inverse Hessian over the current retained set. Crucially, Proposition 4.2 in ZHANGB2024 proves that the sequential approximation error has the same upper bound as the single-step case, because: (1) the weight norm constraint makes $\|w^* - \tilde{w}^*\|_2^2$ bounded independently of the unlearned set, and (2) the gradient norm decreases at each step as parameters approach a local optimum.

In [[Certified Machine Unlearning via Noisy Stochastic Gradient Descent|CHIEN2024]], sequential unlearning is handled through the [[W-infinity distance tracking for unlearning|W-infinity distance]] framework. The triangle inequality of the $W_\infty$ metric (a true metric, unlike Renyi divergence) allows the initial $W_\infty$ distance bound $Z_B^{(s+1)}$ for the $(s+1)$-th request to be bounded as $\min(c^{K_s \cdot n/b} \cdot Z_B^{(s)} + Z_B, 2R)$, where $c$ is the contraction rate. This yields bounds that grow linearly with the number of unlearning requests, compared to exponential growth in Langevin-dynamics-based approaches that must use the weak triangle inequality of Renyi divergence (which doubles the divergence order $\alpha$ at each step).

The practical implication is that certified unlearning can be applied incrementally in production systems without the certification budget degrading catastrophically as deletion requests accumulate.

---
#concept
