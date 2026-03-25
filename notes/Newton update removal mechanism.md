---
aliases:
  - "Newton step unlearning"
  - "Hessian-based removal"
  - "certified removal mechanism"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[approximate unlearning]]"
Created: "[[22-03-2026]]"
---
The Newton update removal mechanism is the foundational algorithm for certified data removal from parametric models. Given a model $w^*$ trained on dataset $D$, it approximates the retrained model $w^*_{D'}$ (trained on $D' = D \setminus \{(x_n, y_n)\}$) using a single Newton step: $w^- = w^* + H_{w^*}^{-1} \Delta$, where $H_{w^*} = \nabla^2 L(w^*; D')$ is the Hessian of the loss evaluated on the remaining data, and $\Delta = \lambda w^* + \nabla \ell(w^{*T} x_n, y_n)$ is the gradient of the loss at the removed point.

This is equivalent to the influence function applied with $\epsilon = -1/n$, making a direct connection between data deletion and the influence function literature. The mechanism is exact for least-squares regression (where the Hessian is constant) and approximate for logistic regression and other nonlinear losses.

## Algorithm
1. **Precomputation** (offline, $O(d^2 n)$): Form Hessian $H = \sum \nabla^2 \ell(w^{*T} x_i, y_i) + \lambda n I$
2. **On removal request** (online, $O(d^3)$):
   - Compute $\Delta = \lambda w^* + \nabla \ell(w^{*T} x_n, y_n)$
   - Compute $w^- = w^* + H^{-1}\Delta$
   - Check gradient residual $\|\nabla L(w^-; D')\|_2$
3. **Certification**: If residual $\leq \sigma \epsilon / c$, the removal is certified; otherwise retrain

## Key Properties
- **Gradient residual**: $\|\nabla L(w^-; D')\|_2 \leq \gamma(n-1)\|H^{-1}\Delta\|_2^2$ (worst-case)
- **Computational cost**: $O(d^3)$ per removal (dominated by Hessian solve), $O(d^2 n)$ precomputation
- **Batch removal**: $w^{(-m)} = w^* + [H_{w^*}^{(m)}]^{-1} \Delta^{(m)}$, residual scales as $O(m^2)$
- **Limitation**: Requires convex loss for theoretical guarantees; approximation for deep networks
- **Data-dependent bounds**: Can be orders of magnitude tighter than worst-case via Corollary 1
- Used as building block by [[Fair Machine Unlearning]], [[Fast Model Debias with Machine Unlearning]], and [[Certified Machine Unlearning via Noisy Stochastic Gradient Descent]]

---
#method
