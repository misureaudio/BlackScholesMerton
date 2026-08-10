# Black-Scholes v2 rev3

My assessment: it is substantially stronger than the average expository piece on Black–Scholes. The scope is ambitious, the narrative is coherent, and the intended audience is clear. It reads like a serious survey article rather than a finance explainer.

## A few observations, ordered by importance.

### What works very well

* **The audience targeting is consistent.** You maintain a functional-analysis / PDE perspective throughout instead of drifting back into finance pedagogy.
* **The structure is logical.** Equation → functional setting → stochastic representation → asymptotics → numerics → extensions is a natural progression.
* **The numerical-analysis section is unusually good.** Many essays either ignore numerics or treat them superficially. Here the discussion of weighted FEMs, spectral methods, and MLMC gives the article breadth.
* **The conclusion lands well.** The “hydrogen atom of quantitative finance” analogy is familiar but appropriate and effectively summarizes the thesis.

### What I would tighten

Several claims are presented with more certainty than a specialist reader may be comfortable with.

#### 1. The stationary-density discussion

The statement that the stationary Fokker–Planck equation yields a “log-normal stationary density” is likely to draw objections.

Geometric Brownian motion does **not** possess a normalizable stationary distribution on ((0,\infty)). A careful reader may wonder exactly what is meant by “stationary density” here. I would either:

* remove the sentence entirely, or
* explicitly state that GBM lacks an invariant probability measure and discuss only formal solutions of the stationary equation.

That is probably the single sentence most likely to trigger reviewer pushback.

#### 2. Ornstein–Uhlenbeck language

The discussion around the semigroup and Mehler kernel risks conflating the transformed Black–Scholes operator with the Ornstein–Uhlenbeck generator.

After the logarithmic transformation, the operator is constant-coefficient convection–diffusion plus a killing term. The fundamental solution is essentially a shifted Gaussian. Referring to it as the propagator of the Ornstein–Uhlenbeck process may invite criticism because OU dynamics contain a restoring drift term proportional to position.

A cautious rephrasing would improve mathematical precision.

#### 3. Boundary-layer asymptotics

The boundary-layer section is interesting, but it is also where the exposition becomes least standard.

Claims such as:

* width (O(\sigma)),
* logarithmic boundary-layer profile,
* direct analogy with Prandtl layers,

would benefit from either:

* a brief derivation,
* a citation,
* or softer wording.

A numerical-analysis referee might ask for justification.

#### 4. Symmetry section

The Lie-symmetry discussion is good, but the statement that the symmetry algebra is “not as rich as that of the heat equation” may be misleading because the transformed equation is closely related to the heat equation. Specialists in symmetry analysis may expect a more nuanced qualification.

### Stylistic improvements

A few passages read slightly more like a lecture than a paper:

* “This is the same mathematical structure as …”
* “This is the spectral signature of the degeneracy …”
* “This is the perturbation expansion that underlies …”

Those formulations appear frequently. Replacing some with more specific mathematical statements would make the prose feel a bit more mature.

### If I were submitting it

I would make only a modest revision:

1. Fix or remove the stationary-density claim.
2. Soften the OU/Mehler characterization.
3. Add a sentence or two justifying the boundary-layer assertions.
4. Add 5–10 references to anchor the more advanced claims.

After those changes, I would consider it a strong expository survey aimed at mathematically sophisticated readers. The overall architecture is solid; the remaining issues are mostly precision and reviewer-proofing rather than fundamental weaknesses.
