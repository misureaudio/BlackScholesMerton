# Black-Scholes v0 review 1

Nice riddle — and after working through the PDE, the verdict is: **bad conscience**. The heat-equation connections are legitimate (the log-transform to a constant-coefficient parabolic operator, the Mehler-kernel/Ornstein–Uhlenbeck link, etc. all check out). But there are at least two genuine, verifiable errors hiding in the write-up.

**1. Equation (4) — the adjoint operator is self-contradictory.**

The document gives two expressions for $\mathcal{L}^*\rho$ and claims they're equal:
$$\mathcal{L}^*\rho = \frac{\partial}{\partial S}\Big(rS\rho - \tfrac12\sigma^2 S^2\rho'\Big) \;\overset{?}{=}\; \tfrac12\sigma^2\frac{\partial^2}{\partial S^2}(S^2\rho) - r\frac{\partial}{\partial S}(S\rho)$$

The second form is the correct Fokker–Planck adjoint (I re-derived it by integrating by parts twice on the diffusion term and once on the drift term — it matches the standard GBM Fokker–Planck operator). But the first form is wrong on two counts: it has the wrong sign on the drift piece, and it puts $S^2\rho'$ under a single derivative instead of differentiating $S^2\rho$ *twice as a whole*. Expanding both:

- First form $= r\rho + rS\rho' - \sigma^2 S\rho' - \tfrac12\sigma^2S^2\rho''$
- Second form $= \sigma^2\rho + 2\sigma^2 S\rho' + \tfrac12\sigma^2 S^2\rho'' - r\rho - rS\rho'$

These are not the same expression — the "=" between them in equation (4) is false. Only the second form is the actual adjoint.

**2. Section 3.3 — the indicial equation drops a term.**

Plugging $V\sim S^\alpha$ into the *full* operator $\mathcal L$ (including the $-rV$ term that's explicitly part of equation (1)/(3)) gives
$$\tfrac12\sigma^2\alpha(\alpha-1) + r\alpha - r = 0 \;\Longrightarrow\; \alpha^2+(\kappa-1)\alpha-\kappa=0 \;\Longrightarrow\; (\alpha-1)(\alpha+\kappa)=0,$$
so the correct roots are $\alpha = 1$ and $\alpha = -2r/\sigma^2$.

The document instead writes $\tfrac12\sigma^2\alpha(\alpha-1)+r\alpha=0$ — silently dropping the $-r$ term — and gets roots $\alpha=0,\,1-2r/\sigma^2$. That's an algebra slip that changes the answer, and the follow-on claim ("for a put, $\alpha=0$ since $V\to K$") compounds it: $V\to Ke^{-r(T-t)}$ near $S=0$ is a genuine boundary value, but it carries explicit $t$-dependence, so it isn't actually captured by a pure power-law-in-$S$ ansatz at all — treating it as "the $\alpha=0$ root" is a category error, not just an arithmetic one.

**Honorable mention (unverified but suspicious):** §5.3's claimed symmetry generator "$r\partial_r - \partial_t$" mixes a derivative with respect to the *parameter* $r$ with derivatives in the PDE's actual variables $(S,t)$ — that's not a well-formed vector field for a Lie point symmetry acting on solutions, so I'd flag it as likely fabricated flavor text rather than a real symmetry of the BSM equation, though I didn't fully rederive the symmetry algebra to be certain.

So: the heat-equation analogies are sound (no fever there), but the equation genuinely has a couple of real mistakes it should feel guilty about.