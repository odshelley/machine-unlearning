---
aliases:
  - "fair loss function"
  - "L_fair"
hasTopic:
  - "[[fairness-unlearning]]"
isA:
  - "[[fairness constraint]]"
Created: "[[22-03-2026]]"
---
A convex fairness regularizer is a penalty term added to the training loss that encourages group fairness (e.g., Equalized Odds) while maintaining convexity of the overall objective. Convexity is essential for provable unlearning guarantees, as certified removal mechanisms rely on unique optima and bounded gradient residuals.

The Equalized Odds regularizer from Berk et al. (2017), as used in fair machine unlearning, is defined as: 
$$L_{\text{fair}}(\theta, D) = \frac{1}{n_a n_b} \sum_{i\in G_a} \sum_{j\in G_b} \mathbf{1}[y_i = y_j](\langle x_i, \theta\rangle - \langle x_j, \theta\rangle)^2$$
where $G_a$ and $G_b$ are the two demographic subgroups. This penalizes the squared difference in logits between subgroups conditioned on the same label, directly optimizing for Equalized Odds.

## Key Details
- **Full fair loss**: $L(\theta, D) = L_{\text{BCE}}(\theta, D) + \gamma \cdot L_{\text{fair}}(\theta, D)$, where $\gamma$ controls the fairness-accuracy trade-off
- **Non-decomposability**: $L_{\text{fair}}$ involves pairwise comparisons via Cartesian product $N = G_a \times G_b \times G_a \times G_b$, breaking the sum-of-losses structure
- **Equalized Odds variant**: Conditions on label $y$ via indicator $\mathbf{1}[y_i = y_j]$
- **Demographic Parity variant**: $L_{\text{Demo.Par.}}(\theta, D) = \frac{1}{n_a n_b} \sum_{i\in G_a} \sum_{j\in G_b} (\langle x_i, \theta\rangle - \langle x_j, \theta\rangle)^2$ — removes label conditioning
- **Equality of Opportunity variant**: $L_{\text{Eq.Opp.}}(\theta, D)$ — conditions only on true positives ($y=1$)
- **Convexity preserved**: The regularizer is convex in $\theta$ since it is a squared linear function of $\theta$

---
#concept
