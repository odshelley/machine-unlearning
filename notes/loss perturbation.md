---
aliases:
  - "noise perturbation for certified removal"
  - "random loss perturbation"
hasTopic:
  - "[[machine-unlearning]]"
  - "[[differential privacy]]"
isA:
  - "[[output perturbation]]"
Created: "[[22-03-2026]]"
---
Loss perturbation is a technique for achieving certified data removal guarantees by adding a random linear term $b^T w$ to the training loss, where $b$ is sampled from a suitable distribution (Laplace or Gaussian). This noise masks the information leaked by the gradient residual of the Newton update removal mechanism, ensuring that the density of the unlearned model parameters is bounded relative to the retrained model.

The perturbed loss is: $$L_b(w; D) = \sum \ell(w^T x_i, y_i) + \frac{\lambda n}{2}\|w\|_2^2 + b^T w$$ 

The key property is that the noise $b$ shifts the optimal parameters, so any two models trained on adjacent datasets (differing in one point) produce parameter distributions whose density ratio is bounded by $e^\epsilon$.

## Key Details
- **Gaussian mechanism**: $b \sim N(0, c\epsilon'/\epsilon)^d$, achieves $(\epsilon,\delta)$-certified removal with $\delta = 1.5 \cdot \exp(-c^2/2)$
- **Laplace mechanism**: $p(b) \propto \exp(-(\epsilon/\epsilon')\|b\|_2)$, achieves $\epsilon$-certified removal (no $\delta$)
- **Trade-off**: Larger $\sigma$ (more noise) → supports more removals but degrades accuracy
- **Removal budget**: $\sigma\epsilon/c$ total gradient residual budget; accumulated residual $\beta$ tracked across removals
- **Equivalence to output perturbation**: Chaudhuri et al. (2011) showed loss perturbation and output perturbation give similar privacy guarantees
- The noise makes the gradient residual information-theoretically impossible to exploit for membership inference

---
#concept
