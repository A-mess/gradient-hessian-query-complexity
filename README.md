# Gradient–Hessian Query Complexity of Smooth Nonconvex Optimization

**Author:** Qiyuan Chen (The University of Hong Kong, `cqynvd@gmail.com`)

This repository hosts manuscripts establishing tight dimension-free oracle complexity bounds for finding $\varepsilon$-stationary points ($\|\nabla g(\hat{x})\| \le \varepsilon$) of smooth nonconvex functions in $\mathcal{F}_d(\Delta, L_1, L_2)$—the class of twice continuously differentiable functions with initial suboptimality gap $\Delta$, $L_1$-Lipschitz gradient, and $L_2$-Lipschitz Hessian—under hybrid first- and second-order oracle access.

---

## Manuscripts

### 1. Exact Gradient and Exact Hessian Oracles
- **PDF:** [`paper1_exact_hessian.pdf`](./paper1_exact_hessian.pdf)
- **Title:** *Closing the Gradient–Hessian Query Complexity of Smooth Nonconvex Optimization on $\mathcal{F}_d(\Delta, L_1, L_2)$*
- **Main Result:** Under independent hard budgets of $N_1$ first-order queries and $N_2$ exact second-order queries, up to universal constants and with no logarithmic factors, the optimal dimension-free first-order query complexity for $1 \le N_2 \lesssim \Delta L_2^{1/2}\varepsilon^{-3/2}$ is

$$
N_1^*(N_2) = \Theta\left(\min\left\{\Delta L_1^{1/2} L_2^{1/4} \varepsilon^{-7/4},\; \frac{\Delta^{3/2} L_2^{3/4} \varepsilon^{-9/4}}{\sqrt{N_2}}\right\}\right),
$$

matching the pure first-order rate at $N_2 = 0$ and reaching the pure second-order rate at $N_2 \asymp \Delta L_2^{1/2}\varepsilon^{-3/2}$. Both a unified deterministic reset-batch lazy-Hessian extragradient upper bound and matching lower bounds against arbitrary adaptive randomized and deterministic algorithms are provided.
