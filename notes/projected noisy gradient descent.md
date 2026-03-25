---
aliases:
  - "PNGD"
  - "PNSGD"
  - "projected noisy stochastic gradient descent"
hasTopic:
  - "[[machine-unlearning]]"
isA:
  - "[[stochastic gradient descent]]"
Created: "[[22-03-2026]]"
---
Projected noisy gradient descent (PNGD) and its stochastic variant PNSGD are optimization algorithms that add Gaussian noise to gradient updates and project onto a bounded convex set. These algorithms are central to both differential privacy and certified machine unlearning.

The update rule for PNSGD is: $x_{k}^{j+1} = \Pi_{C_R}(x_k^j - \eta g(x_k^j, B^j) + \sqrt{2\eta\sigma^2} W_k^j)$, where $g$ is the mini-batch gradient, $B^j$ is the $j$-th mini-batch, $\sigma$ is the noise standard deviation, and $\Pi_{C_R}$ is projection onto the ball of radius $R$.

## Algorithm
1. Initialize $x_0$ on $C_R = \{x \in \mathbb{R}^d : \|x\| \leq R\}$
2. For each epoch $t = 0, \ldots, T-1$:
   - For each mini-batch $j = 0, \ldots, n/b-1$:
     - Compute mini-batch gradient $g(x_t^j, B^j)$
     - Add Gaussian noise: $x_{t,1} = x_t^j - \eta g + \sqrt{2\eta\sigma^2} W$
     - Project: $x_t^{j+1} = \Pi_{C_R}(x_{t,1})$
3. Output $x_T^0$

## Key Properties
- Converges to a unique stationary distribution $\nu_{D|B}$ for each dataset-batch sequence pair
- The gradient update is $(1-\eta m)$-contractive under $m$-strong convexity when $\eta \leq 1/L$
- Projection does not increase Rényi divergence (data processing inequality)
- Noise $\sigma$ controls privacy-utility trade-off: larger $\sigma$ → stronger privacy, worse utility
- Mini-batch size $b$ controls privacy-complexity trade-off: smaller $b$ → better privacy decay, more iterations per epoch

---
#method
