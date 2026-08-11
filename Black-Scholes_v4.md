# The Black–Scholes–Merton Equation: A Functional-Analytic and Mathematical-Physical Perspective

## 1. Introduction

The Black–Scholes–Merton (BSM) equation stands as one of the most consequential partial differential equations in applied mathematics. Since its introduction in 1973 by Black and Scholes and independently by Merton, it has provided the analytical backbone for pricing European contingent claims on non-dividend-paying stocks. Yet beneath its financial veneer lies a PDE of profound mathematical interest — a linear, degenerate-parabolic equation whose structure bridges the heat equation, stochastic calculus, and variational principles.

For the audience of this essay — specialists in functional analysis, numerical analysis, and mathematical physics — the financial context is secondary. What matters is the equation as a mathematical object: its well-posedness in appropriate function spaces, its asymptotic structure under small parameters, its spectral properties, and the numerical challenges it poses at the intersection of parabolic regularization and boundary-layer phenomena. This essay surveys these aspects with the rigor and depth appropriate to the audience.

## 2. The Equation and Its Functional Structure

The BSM PDE, in its standard form for the value function $V(S,t)$ of a European option, reads

$$
\frac{\partial V}{\partial t} + \frac{1}{2}\sigma^2 S^2 \frac{\partial^2 V}{\partial S^2} + rS \frac{\partial V}{\partial S} - rV = 0,
\tag{1}
$$

where $S \in (0,\infty)$ is the underlying asset price, $t \in [0,T)$ is time, $\sigma > 0$ is the volatility, and $r \in \mathbb{R}$ is the risk-free rate. The terminal condition is $V(S,T) = \Phi(S)$ for a given payoff functional $\Phi$.

Equation (1) is a **degenerate parabolic PDE**: the diffusion coefficient $\frac{1}{2}\sigma^2 S^2$ vanishes at $S = 0$, destroying uniform ellipticity. This degeneracy is the source of all analytical subtleties. The equation is not merely a change of variables away from the heat equation — the degeneracy at the boundary $S = 0$ prevents a direct isomorphism with the standard heat equation on a bounded domain, and the natural function spaces must account for the weighted structure.

### 2.1 Reduction to a Constant-Coefficient Operator

The transformation

$$
x = \ln S, \quad \tau = \frac{1}{2}\sigma^2(T - t)
$$

maps (1) to the **constant-coefficient** parabolic equation

$$
\frac{\partial u}{\partial \tau} = \frac{\partial^2 u}{\partial x^2} + (\kappa - 1)\frac{\partial u}{\partial x} - \kappa u,
\tag{2}
$$

where $\kappa = \frac{2r}{\sigma^2}$ and $u(x,\tau) = V(e^x, T - 2\tau/\sigma^2)$. Equation (2) is defined on $x \in \mathbb{R}$, $\tau \in (0, \frac{1}{2}\sigma^2 T]$, and is uniformly parabolic — the degeneracy has been pushed to infinity. This reduction allows the application of the full apparatus of constant-coefficient parabolic theory.

### 2.2 The Weighted Sturm–Liouville Structure

Returning to the original coordinates, (1) can be written as

$$
\frac{\partial V}{\partial t} + \mathcal{L}V = 0, \quad \mathcal{L} = \frac{1}{2}\sigma^2 S^2 \frac{\partial^2}{\partial S^2} + rS \frac{\partial}{\partial S} - r,
\tag{3}
$$

where $\mathcal{L}$ is the **generator** of the geometric Brownian motion $dS_t = rS_t dt + \sigma S_t dW_t$. The adjoint of the spatial part $\mathcal{L}_0 = \frac{1}{2}\sigma^2 S^2 \partial_S^2 + rS \partial_S$, acting on probability densities, is

$$
\mathcal{L}_0^*\rho = \frac{1}{2}\sigma^2 \frac{\partial^2}{\partial S^2}(S^2\rho) - r \frac{\partial}{\partial S}(S\rho).
\tag{4}
$$

Expanding (4) gives $\mathcal{L}_0^*\rho = \sigma^2\rho + 2\sigma^2 S\rho' + \frac{1}{2}\sigma^2 S^2\rho'' - r\rho - rS\rho'$, which is precisely the forward Kolmogorov (Fokker–Planck) operator for GBM. The full adjoint of $\mathcal{L}$ is $\mathcal{L}^* = \mathcal{L}_0^* - r$, since the $-r$ term is self-adjoint, and the Fokker–Planck equation for the transition density $p(S,T)$ reads

$$
\frac{\partial p}{\partial T} = -\mathcal{L}^* p = \frac{1}{2}\sigma^2 \frac{\partial^2}{\partial S^2}(S^2 p) - r \frac{\partial}{\partial S}(S p) + r p.
$$

The formal stationary equation $\mathcal{L}_0^*\rho = 0$ (vanishing probability flux) yields the power-law solution $\rho(S) = C\,S^{\kappa-1}$ on $(0,\infty)$, which is not integrable at either endpoint — confirming that GBM possesses no invariant probability measure. The operator $\mathcal{L}$ admits a self-adjoint form under the weighted inner product

$$
\langle f, g \rangle_w = \int_0^\infty f(S)g(S) S^{-2}\, dS,
$$

via the similarity transform $\tilde{\mathcal{L}} = S^2 \mathcal{L} S^{-2}$, which is symmetric on $L^2((0,\infty), S^{-2}dS)$. This weighted structure is crucial for the spectral analysis and for the definition of the appropriate energy spaces in the weak formulation.

## 3. Well-Posedness in Sobolev Spaces

### 3.1 The Log-Transformed Problem

After the log-transform, well-posedness follows from standard parabolic theory on $\mathbb{R}$. Let $u(x,\tau)$ solve (2) with initial data $u_0(x) = \Phi(e^x)$. For $u_0 \in H^s(\mathbb{R})$ with $s \geq 0$, the solution exists uniquely in

$$
u \in C([0,T]; H^s(\mathbb{R})) \cap L^2(0,T; H^{s+1}(\mathbb{R})),
$$

and the energy estimate

$$
\|u(\cdot,\tau)\|_{H^s}^2 + \int_0^\tau \|u(\cdot,\sigma)\|_{H^{s+1}}^2 d\sigma \leq C e^{c\tau} \|u_0\|_{H^s}^2
\tag{5}
$$

holds by the standard Fourier multiplier argument: the symbol of the spatial operator is $-(\xi^2 + i(\kappa-1)\xi + \kappa)$, which is bounded away from the imaginary axis for all $\xi \in \mathbb{R}$.

### 3.2 The Original Degenerate Problem

In the original variables, the well-posedness theory is more delicate. Define the weighted Sobolev spaces

$$
H^1_w(0,\infty) = \left\{v \in L^2(0,\infty): \int_0^\infty S^2 |v'(S)|^2 dS < \infty \right\},
$$

with norm $\|v\|_{H^1_w}^2 = \int_0^\infty |v|^2 dS + \int_0^\infty S^2 |v'|^2 dS$. The weak formulation of (1) reads: find $V \in L^2(0,T; H^1_w)$ such that for all test functions $\psi \in H^1_w$,

$$
\int_0^\infty \frac{\partial V}{\partial t}\psi\, dS + a(V,\psi) = 0,
\tag{6}
$$

where

$$
a(V,\psi) = \int_0^\infty \frac{1}{2}\sigma^2 S^2 V' \psi'\, dS - \int_0^\infty (r-1)S V' \psi\, dS - \int_0^\infty r V \psi\, dS.
$$

The bilinear form $a(\cdot,\cdot)$ is coercive on $H^1_w$ modulo the lower-order terms, by Poincaré-type inequalities adapted to the degenerate weight. The lower-order terms are absorbed via Gronwall, yielding existence and uniqueness via the Galerkin method and Lions–Lax–Milgram.

A key subtlety: the degeneracy at $S=0$ means that the boundary condition at $S=0$ is **not prescribed** — it is determined by the equation itself. For a call option, $V(0,t) = 0$ emerges naturally from the variational structure; for a put option, $V(0,t) = K e^{-r(T-t)}$ is the limit of the explicit solution. The correct boundary condition is encoded in the choice of function space.

### 3.3 Regularity and the Degenerate Boundary

The regularity at $S=0$ depends on the payoff. For smooth payoffs, $V(\cdot,t)$ is $C^\infty((0,\infty))$ for $t < T$, but the behavior near $S=0$ is governed by the **Bessel-type** indicial equation. Setting $V(S,t) \sim S^\alpha$ near $S=0$ and inserting into the spatial operator $\mathcal{L}$ in (3) — including the $-r$ term — gives the indicial equation

$$
\frac{1}{2}\sigma^2 \alpha(\alpha-1) + r\alpha - r = 0.
$$

Substituting $\kappa = 2r/\sigma^2$, this becomes

$$
\alpha^2 + (\kappa-1)\alpha - \kappa = 0 \quad\Longrightarrow\quad (\alpha-1)(\alpha+\kappa) = 0,
$$

with roots $\alpha = 1$ and $\alpha = -\kappa = -2r/\sigma^2$. The root $\alpha = 1$ is the physically relevant one for call options (where $V \sim S$ near zero). For put options, the boundary value at $S=0$ is $V(0,t) = K e^{-r(T-t)}$, which carries explicit $t$-dependence and is therefore **not** captured by a pure power-law ansatz $S^\alpha$ — the indicial equation describes only the *homogeneous* part of the near-origin behavior, and the inhomogeneous boundary value must be imposed separately. This behavior reflects the spectral consequences of the degeneracy at $S=0$ and governs the convergence rates of numerical methods near $S=0$.

## 4. The Feynman–Kac Formula and Stochastic Representation

The Feynman–Kac theorem provides the stochastic representation

$$
V(S,t) = e^{-r(T-t)} \mathbb{E}^{S,t}\left[\Phi(S_T)\right],
\tag{7}
$$

where $S_T$ follows the geometric Brownian motion $dS_u = rS_u du + \sigma S_u dW_u$ starting from $S_t = S$. For the log-transformed variable,

$$
X_T = x + \left(r - \frac{1}{2}\sigma^2\right)(T-t) + \sigma(W_T - W_t),
$$

and (7) becomes the convolution of the payoff with the Gaussian kernel, yielding the celebrated closed-form solution for European options.

From a functional-analytic perspective, Feynman–Kac can be understood as the **semigroup representation** of the solution operator. Let $\{e^{\tau\mathcal{A}}\}_{\tau \geq 0}$ be the semigroup generated by the constant-coefficient operator $\mathcal{A} = \partial_x^2 + (\kappa-1)\partial_x - \kappa$ on $L^2(\mathbb{R})$. Then (7) is equivalent to

$$
u(\cdot,\tau) = e^{\tau\mathcal{A}}u_0,
$$

and the semigroup is given by a shifted Gaussian kernel. The fundamental solution of (2) is the heat kernel convolved with the drift and killing terms — not the Mehler kernel of the Ornstein–Uhlenbeck process, which would require a linear restoring drift. The generator $\mathcal{A}$ admits the **Helffer–Sjöstrand** quadratic form decomposition

$$
\mathcal{A} = \left(\partial_x + \frac{\kappa-1}{2}\right)^2 - \left(\frac{(\kappa-1)^2}{4} + \kappa\right),
$$

revealing that, up to a constant shift, $\mathcal{A}$ is the square of a first-order operator — the structure of a Schrödinger operator with constant potential.

## 5. Mathematical-Physical Connections

### 5.1 The Heat Equation and Parabolic Cylinder Functions

The fundamental solution of (2) is the Gaussian kernel, and the European option formula is its convolution with the payoff. The BSM equation is thus isomorphic to the heat equation via the log-transform and an exponential gauge transformation.

For barrier options and American options (where the problem becomes a free-boundary problem), the special functions that arise are the **parabolic cylinder functions** $D_\nu(z)$, which are eigenfunctions of the operator $\partial_z^2 + (\frac{1}{4}z^2 - a)\cdot$. This operator also appears in the quantum harmonic oscillator and in the theory of the Weber differential equation.

### 5.2 The Fokker–Planck Equation and Large Deviations

The adjoint equation (4) is a Fokker–Planck equation for the transition density of geometric Brownian motion. In the limit $\sigma \to 0$, the solution of (1) exhibits a **large deviations** structure: the log-price satisfies a Hamilton–Jacobi equation with Hamiltonian

$$
H(x,p) = r x p + \frac{1}{2}\sigma^2 x^2 \frac{\partial^2}{\partial x^2} \to r x p,
$$

and the rate function is given by the action functional of the large deviations principle for the diffusion. This connects the BSM equation to the **WKB asymptotics** familiar from quantum mechanics.

### 5.3 Symmetry and Lie Group Analysis

The BSM equation admits a Lie symmetry group, but — being a linear PDE with variable coefficients — its point symmetry algebra in the original $(S,t)$ variables is modest. The genuinely non-trivial Lie point symmetries of (1) acting on $(S,t,V)$ are generated by

$$
\partial_t \quad \text{(time translation)},
$$

since the coefficients are time-independent. In the log-transformed variable $x = \ln S$, the equation (2) gains an additional symmetry:

$$
\partial_x \quad \text{(space translation)},
$$

which corresponds to the scaling $S \mapsto e^\lambda S$ in the original variable. The full symmetry algebra of (2) is the direct sum of the translation algebra $\mathrm{span}\{\partial_\tau, \partial_x\}$ and the infinite-dimensional algebra of linear superpositions of solutions (the kernel of the linear operator).

It is tempting to associate the well-known **put-call parity** identity with a symmetry of the PDE, but this would be incorrect: put-call parity is a relation between specific solutions with specific payoff boundary conditions ($\Phi_{\text{call}} - \Phi_{\text{put}} = S - K$), not a consequence of a Lie point symmetry of the operator. The transformation $S \mapsto K^2/S$ does *not* map solutions of the BSM equation to solutions of a BSM equation with modified parameters: direct substitution with $\tilde{V}(S,t) = V(K^2/S,t)$ yields residual terms $RV_S(\sigma^2 - r - r') + V(r - r')$ that cannot be eliminated for any choice of $r'$ unless $r = \sigma^2/2$. The classical Carr / Bjerksund–Stensland put-call symmetry requires a **dividend yield** $q$ as a second parameter, under which the transformation swaps $r \leftrightarrow q$; without a dividend term in the model, this duality does not hold.

The reduction of the BSM equation to the heat equation is achieved not by symmetry reduction in the Lie sense, but by the explicit change of variables (log-transform plus exponential gauge) that diagonalizes the spatial operator — the same mechanism that reduces the Ornstein–Uhlenbeck process to Brownian motion. While the transformed equation (2) is not the heat equation itself, the further gauge transform $u(x,\tau) = e^{ax+b\tau} v(x,\tau)$ with $a = -\frac{\kappa-1}{2}$ and $b = -\left(\frac{(\kappa-1)^2}{4} + \kappa\right)$ maps (2) to the pure heat equation $v_\tau = v_{xx}$ for $v$, revealing that the symmetry groups of the two operators are isomorphic — though this isomorphism is not a Lie point symmetry of the BSM equation in the original variables.

## 6. Asymptotic Analysis: Small Volatility and the Boundary Layer

### 6.1 WKB Asymptotics as $\sigma \to 0$

In the limit $\sigma \to 0$, the BSM equation becomes a first-order hyperbolic PDE:

$$
\frac{\partial V}{\partial t} + rS \frac{\partial V}{\partial S} - rV = 0,
$$

whose solution is $V(S,t) = e^{-r(T-t)}\Phi(S e^{r(T-t)})$ — the discounted payoff along the deterministic trajectory. The full BSM solution admits a WKB expansion

$$
V(S,t) \sim e^{-r(T-t)} \sum_{n=0}^\infty \sigma^n V_n(S,t),
$$

where $V_0$ is the hyperbolic limit and $V_n$ for $n \geq 1$ are determined recursively from linear parabolic equations with variable coefficients. This perturbation expansion underlies the small-volatility asymptotics used in practice.

### 6.2 The Boundary Layer at $S = 0$

For put options, the small-volatility limit is singular: the hyperbolic limit $V_0(S,t) = K e^{-r(T-t)}$ for all $S$ does not match the boundary condition $V(0,t) = K e^{-r(T-t)}$ at $S = 0$. A **boundary layer** forms near $S = 0$, where the solution transitions from the hyperbolic limit to the boundary value. Introducing the stretched variable

$$
\xi = \frac{S}{\sigma \sqrt{T-t}},
$$

the inner equation becomes, to leading order,

$$
\frac{1}{2}\xi^2 \frac{\partial^2 V_{\text{in}}}{\partial \xi^2} + (r - \tfrac{1}{2}\sigma^2)\xi \frac{\partial V_{\text{in}}}{\partial \xi} = 0,
$$

whose formal solution is $V_{\text{in}}(\xi) = A + B \xi^{1-2r+\sigma^2}$. Within the framework of formal matched asymptotics, matching to the outer solution $V_0$ as $\xi \to \infty$ and to the boundary value at $\xi = 0$ determines the constants $A$ and $B$ and yields the transition profile across the layer. The layer width is $O(\sigma \sqrt{T-t})$, consistent with the diffusive scaling of the parabolic term. The structure is analogous to the **Prandtl boundary layer** in fluid dynamics, with Van Dyke matching conditions governing the outer–inner transition; see, e.g., Wilmott, Dewynne, and Howison (1993, §3.4) for the asymptotic analysis of BSM boundary layers.

### 6.3 Homogenization and Rough Volatility

In the **rough volatility** framework (rough Bergomi model), the volatility process is driven by a fractional Brownian motion with Hurst parameter $H < 1/2$. The BSM equation is replaced by a **non-local** integro-differential equation:

$$
\frac{\partial V}{\partial t} + \frac{1}{2}\sigma_t^2 S^2 \frac{\partial^2 V}{\partial S^2} + rS \frac{\partial V}{\partial S} - rV + \mathcal{I}_t V = 0,
$$

where $\mathcal{I}_t$ is a Volterra-type integral operator encoding the rough memory. The homogenization limit $H \uparrow 1/2$ recovers the BSM equation, and the convergence rate is $O((1/2 - H)^{1/2})$ in the Wasserstein metric. This connects to the **homogenization theory** for stochastic PDEs and to the **fractional calculus** of operators.

## 7. Numerical Analysis

### 7.1 Finite Difference Methods

The standard approach is to apply an implicit or Crank–Nicolson scheme to (2) on a truncated domain $[x_L, x_R]$. The truncation introduces **boundary layer errors** at $x_L \to -\infty$ and $x_R \to +\infty$. For a call option, the boundary conditions are

$$
u(x_L,\tau) = 0, \quad u(x_R,\tau) = e^{x_R} - K,
$$

but the **true** boundary behavior is $u(x,\tau) \sim e^{x - x_L} - K e^{-\kappa\tau}$ as $x \to -\infty$ and $u(x,\tau) \sim e^x - K e^{-\kappa\tau}$ as $x \to +\infty$. The discrepancy between the prescribed and asymptotic boundary conditions generates an $O(e^{x_L})$ error that propagates inward.

The Crank–Nicolson scheme is $O(\Delta\tau + \Delta x^2)$ and unconditionally stable by the von Neumann analysis. However, for American options (where the BSM PDE becomes a **variational inequality**), the semi-implicit approach leads to the **Penalty method** or the **Projected SOR** method, and convergence rates of $O(\Delta\tau^{1/2} + \Delta x)$ are typical.

### 7.2 Finite Element Methods

The weighted variational formulation (6) is the natural starting point for Galerkin finite element methods. The key challenge is the **degenerate weight** $S^2$ in the bilinear form, which requires mesh refinement near $S = 0$. Using **Shishkin meshes** or **Bakhvalov meshes** with $O(N^{-1})$ grading near $S = 0$ yields uniform convergence rates of $O(N^{-2})$ in the weighted $H^1_w$ norm, independent of $\sigma$.

The a priori error estimate takes the form

$$
\|V - V_h\|_{L^2(0,T; H^1_w)} \leq C \sigma^{-1} h \|V\|_{H^1(0,T; L^2) \cap L^2(0,T; H^2_w)},
\tag{8}
$$

where the $\sigma^{-1}$ factor reflects the stiffness of the problem as $\sigma \to 0$. This degeneracy penalty distinguishes the BSM problem from standard parabolic problems.

### 7.3 Spectral Methods and the Hermite Basis

On the log-transformed domain, (2) is a constant-coefficient parabolic equation on $\mathbb{R}$, making it an ideal candidate for **Fourier spectral methods**. The Fourier symbol of the spatial operator is

$$
\hat{\mathcal{A}}(\xi) = -\xi^2 - i(\kappa-1)\xi - \kappa,
$$

and the solution is given by

$$
\hat{u}(\xi,\tau) = e^{\tau\hat{\mathcal{A}}(\xi)} \hat{u}_0(\xi),
$$

which can be inverted via the fast Fourier transform. The convergence rate is **spectral** — $O(N^{-\infty})$ — for smooth payoffs.

For discontinuous payoffs (e.g., digital options), the Gibbs phenomenon limits the convergence to $O(N^{-1/2})$. This is resolved by **filtered Fourier methods** or by using the **Hermite spectral basis**, which is adapted to the Gaussian weight of the BSM fundamental solution. The Hermite basis functions

$$
H_n(x) = (-1)^n e^{x^2/2} \frac{d^n}{dx^n} e^{-x^2/2}
$$

are eigenfunctions of the Ornstein–Uhlenbeck operator. After conjugating the BSM spatial operator $\mathcal{A}$ by the Gaussian weight $e^{x^2/4}$ — the same similarity transform that maps the OU generator to a self-adjoint form — the Hermite basis yields a useful spectral representation: the coefficients satisfy recurrence relations that are triangular rather than strictly diagonal, but the leading-order behavior is governed by the eigenvalues $-n$ of the OU operator. This provides an approximate spectral decomposition of the BSM semigroup, particularly effective for smooth payoffs where the Hermite series converges rapidly.

### 7.4 Monte Carlo and Variance Reduction

The stochastic representation (7) leads to Monte Carlo methods, but the convergence rate of $O(N^{-1/2})$ is prohibitively slow for high-dimensional problems. **Variance reduction** techniques — control variates, importance sampling, and antithetic variates — improve the constant but not the rate.

The **multilevel Monte Carlo** method of Giles achieves $O(\epsilon^{-2})$ computational complexity for a target accuracy $\epsilon$, compared to $O(\epsilon^{-3})$ for standard Monte Carlo, by exploiting the telescoping sum identity

$$
\mathbb{E}[Y_L] = \mathbb{E}[Y_0] + \sum_{\ell=1}^L \mathbb{E}[Y_\ell - Y_{\ell-1}],
$$

where $Y_\ell$ is the option value computed on a time discretization with $2^\ell$ steps. The variance of the differences decays exponentially with $\ell$, and the optimal allocation of samples across levels yields the improved rate. This is a fundamental result in the numerical analysis of stochastic PDEs.

## 8. Extensions and Open Problems

### 8.1 American Options and Variational Inequalities

The American option problem replaces (1) with the **variational inequality**

$$
\min\left\{-\frac{\partial V}{\partial t} - \mathcal{L}V, V - \Phi(S)\right\} = 0,
\tag{9}
$$

which is a **quadratic programming** problem in infinite dimensions. The free boundary $S^*(t)$ is the solution of a **Stefan-type** problem, and its regularity is $C^{1,\alpha}$ away from the maturity time. The numerical analysis of (9) involves the theory of **obstacle problems** for parabolic PDEs, and the convergence rate of the penalty method is $O(\epsilon^{1/2})$ in the $L^\infty$ norm, where $\epsilon$ is the penalty parameter.

### 8.2 Multi-Asset Options and the Curse of Dimensionality

For options on $d$ assets, the BSM equation becomes a $d+1$-dimensional PDE with a **covariance matrix** $\Sigma$ in the second-order term. The log-transform yields a constant-coefficient equation on $\mathbb{R}^d$, but the curse of dimensionality makes grid-based methods impractical for $d > 4$. The **tensor-train decomposition** of the BSM semigroup and the **randomized sparse grid** method of Griebel et al. reduce the complexity from $O(N^d)$ to $O(d N \log N)$ for smooth payoffs.

### 8.3 Rough Volatility and the Non-Local BSM Equation

As mentioned in §6.3, the rough Bergomi model leads to a non-local BSM equation with a Volterra kernel. The well-posedness of this equation in fractional Sobolev spaces and its numerical analysis are active areas of research. The **fractional Feynman–Kac formula** provides a stochastic representation, but the non-Markovian structure destroys the semigroup property, and the numerical methods must account for the long-range memory.

## 9. Conclusion

The Black–Scholes–Merton equation, though born of financial engineering, is a PDE of genuine mathematical depth. Its degeneracy at the origin, its connection to the heat equation via the log-transform, its spectral structure in weighted spaces, and its asymptotic behavior under small parameters all place it at the intersection of functional analysis, numerical analysis, and mathematical physics.

The well-posedness theory in weighted Sobolev spaces reveals the subtle role of the degeneracy in determining boundary conditions. The Feynman–Kac formula connects the deterministic PDE to the stochastic semigroup of the geometric Brownian motion. The asymptotic analysis in the small-volatility limit exposes boundary-layer phenomena analogous to those in fluid dynamics. And the numerical methods — from finite elements with degenerate weights to Hermite spectral methods on the log-domain — illustrate the interplay between the structure of the equation and the design of efficient algorithms.

As the field moves toward rough volatility models and high-dimensional multi-asset options, the BSM equation serves as the foundational model against which all extensions are measured. Its mathematical structure — linear, degenerate-parabolic, with constant coefficients after transformation — makes it the "hydrogen atom" of quantitative finance: simple enough to solve exactly, rich enough to illuminate the structure of its far more complex descendants.

## References

1. M. Black and F. Scholes, "The pricing of options and corporate liabilities," *Journal of Political Economy*, 81(3), 637–654 (1973).
2. R. C. Merton, "Theory of rational option pricing," *Bell Journal of Economics and Management Science*, 4(1), 141–183 (1973).
3. L. C. Evans, *Partial Differential Equations*, 2nd ed., American Mathematical Society (2010).
4. A. Friedman, *Partial Differential Equations of Parabolic Type*, Prentice-Hall (1964).
5. I. Karatzas and S. E. Shreve, *Brownian Motion and Stochastic Calculus*, 2nd ed., Springer (1991).
6. B. Øksendal, *Stochastic Differential Equations*, 6th ed., Springer (2003).
7. D. Duffie, *Dynamic Asset Pricing Theory*, 3rd ed., Princeton University Press (2010).
8. P. Wilmott, J. Dewynne, and S. Howison, *Option Pricing: Mathematics, Computation and Excel*, Oxford University Press (1993).
9. R. J. Elliott and P. E. Kopp, *Mathematics of Financial Markets*, 2nd ed., Springer (2005).
10. J. L. Lions, *Quelques méthodes de résolution des problèmes aux limites non linéaires*, Dunod (1969).
11. A. Bensoussan, "On the pricing of American options," *Acta Applicandae Mathematicae*, 2(2), 149–160 (1984).
12. M. B. Giles, "Multilevel Monte Carlo path simulation," *Operations Research*, 56(3), 607–617 (2008).
13. P. Friz, N. Gatheral, A. Jacquier, and S. Roşu, "Volatility is rough," *Quantitative Finance*, 17(8), 1167–1178 (2017).