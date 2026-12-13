# Gradient–Hessian Query Complexity of Smooth Nonconvex Optimization

**Author:** Qiyuan Chen (The University of Hong Kong, `cqynvd@gmail.com`)

This repository hosts manuscripts establishing tight dimension-free oracle complexity bounds for finding $\varepsilon$-stationary points ($\lVert \nabla g(\hat{x}) \rVert \le \varepsilon$) of smooth nonconvex functions in $\mathcal{F}_d(\Delta, L_1, L_2)$—the class of twice continuously differentiable functions with initial suboptimality gap $\Delta$, $L_1$-Lipschitz gradient, and $L_2$-Lipschitz Hessian—under hybrid first- and second-order oracle access.

---

## Manuscripts

### 1. Exact Gradient and Exact Hessian Oracles
- **PDF:** [`paper1_exact_hessian.pdf`](./paper1_exact_hessian.pdf)
- **Title:** *Closing the Gradient–Hessian Query Complexity of Smooth Nonconvex Optimization on* $\mathcal{F}_d(\Delta, L_1, L_2)$
- **Main Result:** Under independent hard budgets of $N_1$ first-order queries and $N_2$ exact second-order queries, up to universal constants and with no logarithmic factors, the optimal dimension-free first-order query complexity for $1 \le N_2 \lesssim \Delta L_2^{1/2}\varepsilon^{-3/2}$ is

$$
N_1^*(N_2) = \Theta\left(\min\left\lbrace \Delta L_1^{1/2} L_2^{1/4} \varepsilon^{-7/4},\medspace \frac{\Delta^{3/2} L_2^{3/4} \varepsilon^{-9/4}}{\sqrt{N_2}} \right\rbrace\right),
$$

matching the pure first-order rate at $N_2 = 0$ and reaching the pure second-order rate at $N_2 \asymp \Delta L_2^{1/2}\varepsilon^{-3/2}$. Both a unified deterministic reset-batch lazy-Hessian extragradient upper bound and matching lower bounds against arbitrary adaptive randomized and deterministic algorithms are provided.

---

### 2. Exact Gradient and Inexact Hessian Oracles
- **PDF:** [`paper2_inexact_hessian.pdf`](./paper2_inexact_hessian.pdf)
- **Title:** *Nonconvex Optimization with Exact Gradients and Inexact Hessians: Optimal Query Tradeoffs, Lazy-Hessian Adaptivity, and Gradient Transport*
- **Main Result:** Under $N_1$ exact first-order queries and $N_2$ $\delta$-approximate (inexact) Hessian queries satisfying $\lVert H_x - \nabla^2 g(x) \rVert_{\mathrm{op}} \le \delta$, we remove all polylogarithmic overhead, achieve value-free joint adaptivity to unknown $(L_1, \delta)$ (even against adaptive adversarial Hessian errors), and establish tight minimax bounds across all budget regimes:

1. **Lazy-Hessian regime ($1 \le N_2 \lesssim \Delta\sqrt{L_2}\thinspace\varepsilon^{-3/2}$):** optimal first-order complexity saturates at the sharp curvature-masking floor

$$
N_{1,\mathrm{H}}^*(N_2) = \Theta\left(\Delta L_2^{1/4}\min\left\lbrace L_1,\medspace \max\left(\delta,\thinspace \frac{\Delta L_2}{N_2\varepsilon}\right) \right\rbrace^{1/2}\varepsilon^{-7/4}\right).
$$

2. **Hessian-rich gradient-transport regime ($N_2 \gtrsim \Delta\sqrt{L_2}\thinspace\varepsilon^{-3/2}$):** under separate Hessian-only queries $H_x$, we prove a strict polynomial separation between deterministic and randomized algorithms (already at $\delta = 0$ and with exact function values), requiring $N_2 = \Theta\big((\Delta\sqrt{L_2}\thinspace\varepsilon^{-3/2})^{4/3}\big)$ randomized versus $N_2 = \Theta\big((\Delta\sqrt{L_2}\thinspace\varepsilon^{-3/2})^2\big)$ deterministic Hessian queries to reach $O(1)$ gradient queries, subject to a common coherent-error reset floor $\Theta(\Delta\delta / \varepsilon^2)$.
3. **Bundled second-order queries & lazy-Hessian weighted cost:** we also characterize bundled queries $(g(x), \nabla g(x), H_x)$ and the optimal weighted cost $c_1(N_1 + m N_2)$ across all relative Hessian prices $m = c_2/c_1 \ge 1$, identifying the sharp free-inexactness threshold $\delta_m = \sqrt{L_2\varepsilon}\thinspace\max\lbrace m^{2/3}, (m/T)^2 \rbrace$.
