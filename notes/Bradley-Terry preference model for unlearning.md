---
aliases:
  - Bradley-Terry unlearning
  - preference-guided unlearning
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[preference model]]"
Created: "[[25-03-2026]]"
---

The **Bradley-Terry preference model** is used in [[Partial Model Collapse]] to guide which self-generated response to fine-tune on during the unlearning process.

## Formulation

Given $n$ items $x_1, \ldots, x_n$ and a reward function $r: \mathcal{X} \to [0, r^*]$, the generalized Bradley-Terry model with temperature $\tau$ selects:

$$\Pr_{\hat{x} \sim \mathcal{BT}_\tau(x_1,\ldots,x_n)}[\hat{x} = x_i] = \frac{e^{r(x_i)/\tau}}{\sum_{j=1}^n e^{r(x_j)/\tau}}$$

In practice, PMC uses the argmax approximation ($\tau \to 0$): $\hat{x} = \arg\max_i r(x_i)$.

## Reward Design for Unlearning

$r(x) = 1 - \text{ROUGE-L}(x, y)$ where $y$ is the original model output. This rewards responses that are maximally dissimilar from the pre-unlearning answer, driving the model's output distribution away from memorized content.

---
#concept
