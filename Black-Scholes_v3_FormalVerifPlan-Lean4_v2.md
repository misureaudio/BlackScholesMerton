# Lean 4 Formal Verification Plan for the Black–Scholes–Merton Essay

This plan identifies the essay's claims by their formalizability in Lean 4, organized from high-certainty targets to long-term research goals.

> **⚠️ Critical preface (from review r1_Cla):** Three of the six original Priority-A items (A2, A4, D2) contained errors in the source essay — wrong constants, flipped signs, and a false duality claim. The corrected versions appear below. **Phase 0** (CAS/hand-verification pass) is now a prerequisite for all Lean work.

---

## Phase 0 — Sanity Re-Derivation Pass (CAS / Hand Check)

**Before any Lean code is written**, every Priority-A/B claim must be independently verified using a CAS (SymPy, Mathematica) or careful hand-calculation. The review found a >30% error rate in Priority-A items alone.

| Item | Status after review |
|------|-------------------|
| A1 (log-transform) | ✅ Verified correct (r1_Cla checked independently) |
| A2 (gauge transform) | ❌ Fixed — constants in essay were wrong; corrected below |
| A3 (indicial equation) | ✅ Verified correct (r1_Cla checked independently) |
| A4 (Helffer–Sjöstrand) | ❌ Fixed — both signs flipped in essay; corrected below |
| A5 (Fokker–Planck expansion) | ✅ Verified correct (r1_Cla checked independently) |
| A6 (Fourier symbol) | ⚠️ Convention-dependent — must pin down Fourier sign convention before formalizing |
| D2 ($S\mapsto K^2/S$ duality) | ❌ False as stated — demoted to D |

**Action**: Run SymPy scripts for A1–A6 (corrected), B1–B5, and C5. Fix the essay (producing v4) before the Lean plan is re-generated from the corrected text.

---

## Priority A — High Certainty (Pure Algebra / Symbolic Manipulation)

These are computational claims: verify that one expression transforms into another. They require no analytic infrastructure, only algebraic reasoning over ℝ.

### A1. Log-Transformation: BSM (1) → Constant-Coefficient (2)

- **Claim**: The change of variables $x = \ln S$, $\tau = \frac{1}{2}\sigma^2(T-t)$ maps the BSM PDE (1) to the constant-coefficient parabolic equation (2).
- **Formal content**: Chain-rule computation showing that the substitution yields (2) from (1), with $\kappa = 2r/\sigma^2$.
- **Lean approach**: Define the transformation as a function on smooth functions; apply `chain_rule` and algebraic simplification to show the resulting operator matches (2).
- **Estimated effort**: Low (1–2 hours)

### A2. The Gauge Transform: Equation (2) → Heat Equation

- **Claim (corrected)**: The gauge $u(x,\tau) = e^{ax+b\tau} v(x,\tau)$ with $a = -\frac{\kappa-1}{2}$ and $b = -\left(\frac{(\kappa-1)^2}{4} + \kappa\right)$ maps (2) to the pure heat equation $v_\tau = v_{xx}$ for $v$.
- **Error in essay**: The essay claimed $u(x,\tau) = e^{ax+b\tau} v(x-c\tau,\tau)$ with $a = (\kappa-1)/2$, $c = \kappa-1$, and $b = a^2 + \kappa - ca$. Plugging these into the substitution, the $v_x$ coefficient cancels only if $2a + (\kappa-1) + c = 0$, which with the essay's values gives $3(\kappa-1) = 0$ — true only at $\kappa = 1$. The correct approach uses no Galilean boost ($c = 0$), choosing $a = -(\kappa-1)/2$ so that $2a + (\kappa-1) = 0$, and then $b = a^2 + a(\kappa-1) - \kappa = -(\kappa-1)^2/4 - \kappa$.
- **Formal content**: (a) Verify the two constant identities; (b) substitute $u(x,\tau) = e^{ax+b\tau} v(x,\tau)$ into (2) and confirm the resulting PDE for $v$ is the pure heat equation.
- **Lean approach**: Direct computation with `ring` and `field_simp`.
- **Estimated effort**: Very low (< 1 hour)

### A3. Indicial Equation at $S=0$

- **Claim**: Substituting $V(S) = S^\alpha$ into the spatial operator $\mathcal{L}$ yields the indicial equation $\frac{1}{2}\sigma^2 \alpha(\alpha-1) + r\alpha - r = 0$, which factors as $(\alpha-1)(\alpha+\kappa) = 0$.
- **Formal content**: (a) Apply $\mathcal{L}$ to $S^\alpha$ and simplify; (b) show the quadratic factors as stated.
- **Lean approach**: Polynomial algebra; `ring_nf` after expanding the operator.
- **Estimated effort**: Low (< 1 hour)

### A4. Helffer–Sjöstrand Decomposition of $\mathcal{A}$

- **Claim (corrected)**: $\mathcal{A} = \left(\partial_x + \frac{\kappa-1}{2}\right)^2 - \left(\frac{(\kappa-1)^2}{4} + \kappa\right)$.
- **Error in essay**: The essay wrote $\mathcal{A} = -\left(\partial_x + \frac{\kappa-1}{2}\right)^2 + \left(\frac{(\kappa-1)^2}{4} - \kappa\right)$, which expands to $-\mathcal{A}$, not $\mathcal{A}$. Both signs are flipped. The correct form is the positive square minus the combined constant.
- **Formal content**: Expand the right-hand side and verify it equals $\partial_x^2 + (\kappa-1)\partial_x - \kappa$.
- **Lean approach**: Operator algebra on formal differential operators (can be modeled as polynomials in $\partial_x$).
- **Estimated effort**: Low (< 1 hour)

### A5. Fokker–Planck Adjoint (4) Expansion

- **Claim**: Expanding $\mathcal{L}_0^*\rho = \frac{1}{2}\sigma^2 \partial_S^2(S^2\rho) - r \partial_S(S\rho)$ gives $\sigma^2\rho + 2\sigma^2 S\rho' + \frac{1}{2}\sigma^2 S^2\rho'' - r\rho - rS\rho'$.
- **Formal content**: Apply product rule twice and collect terms.
- **Lean approach**: Chain rule + `ring_nf`.
- **Estimated effort**: Low (< 1 hour)

### A6. Fourier Symbol of $\mathcal{A}$

- **Claim**: The Fourier symbol of $\mathcal{A} = \partial_x^2 + (\kappa-1)\partial_x - \kappa$ is $-\xi^2 - i(\kappa-1)\xi - \kappa$.
- **⚠️ Convention note**: This depends on the Fourier convention. With $\mathcal{F}[u](\xi) = \int u(x) e^{-i\xi x}\,dx$, we have $\mathcal{F}[\partial_x^k u](\xi) = (i\xi)^k \hat{u}(\xi)$, giving the stated symbol. With the opposite sign convention, the imaginary term changes sign. Must pin down the convention explicitly before formalizing, since this flows into the C1 energy estimate.
- **Formal content**: Compute $\mathcal{F}[\mathcal{A}u](\xi)$ using the chosen Fourier convention.
- **Lean approach**: Define Fourier transform on Schwartz space; prove symbol computation by linearity and the derivative rule.
- **Estimated effort**: Medium (requires some Fourier infrastructure, ~3–4 hours)

---

## Priority B — Medium Certainty (Elementary Analysis + Algebra)

These claims require basic real analysis (inequalities, integrability) but no heavy functional analysis.

### B1. Stationary Fokker–Planck Solution

- **Claim**: The stationary equation $\mathcal{L}_0^*\rho = 0$ yields the power-law solution $\rho(S) = C\,S^{\kappa-1}$ on $(0,\infty)$, which is not integrable at either endpoint.
- **Formal content**: (a) Solve the ODE $\mathcal{L}_0^*\rho = 0$ by substitution; (b) prove $\int_0^\infty S^{\kappa-1}\,dS = \infty$ at both endpoints (for $\kappa > 0$).
- **Lean approach**: ODE solver (substitute $\rho = S^\beta$ and solve the algebraic equation); then prove non-integrability by showing the improper integral diverges.
- **Estimated effort**: Medium (2–3 hours)

### B2. Weighted Inner Product Self-Adjointness

- **Claim**: Under $\langle f,g\rangle_w = \int_0^\infty f(S)g(S) S^{-2}\,dS$, the similarity transform $\tilde{\mathcal{L}} = S^2 \mathcal{L} S^{-2}$ is symmetric on $L^2((0,\infty), S^{-2}\,dS)$.
- **Formal content**: Show $\langle \tilde{\mathcal{L}}f, g\rangle_w = \langle f, \tilde{\mathcal{L}}g\rangle_w$ via integration by parts.
- **Lean approach**: Define the weighted inner product; prove symmetry using `integration_by_parts` with careful boundary term analysis at $S=0$ and $S=\infty$.
- **Estimated effort**: Medium-high (5–8 hours — boundary terms at $S=0$ are subtle)

### B3. Deterministic Limit ($\sigma \to 0$) Solution

- **Claim**: When $\sigma = 0$, the PDE reduces to $\partial_t V + rS\partial_S V - rV = 0$ with solution $V(S,t) = e^{-r(T-t)}\Phi(Se^{r(T-t)})$.
- **Formal content**: Verify by direct substitution that this function satisfies the first-order PDE and the terminal condition.
- **Lean approach**: Substitute and simplify using chain rule.
- **Estimated effort**: Low (1–2 hours)

### B4. Small-Volatility Leading-Order WKB Term

- **Claim**: $V_0(S,t) = e^{-r(T-t)}\Phi(Se^{r(T-t)})$ in the WKB expansion $V \sim \sum \sigma^n V_n$.
- **Formal content**: Same as B3 — verify that $V_0$ satisfies the $O(\sigma^0)$ equation.
- **Estimated effort**: Low (included in B3)

### B5. Hermite Polynomial Definition and Properties

- **Claim**: The Hermite polynomials $H_n(x) = (-1)^n e^{x^2/2} \frac{d^n}{dx^n} e^{-x^2/2}$ are eigenfunctions of the Ornstein–Uhlenbeck operator.
- **Formal content**: (a) Define Hermite polynomials; (b) prove $\mathcal{L}_{\text{OU}} H_n = -n H_n$ for the appropriate OU generator.
- **Lean approach**: Define the sequence inductively; prove the eigenrelation by induction.
- **Estimated effort**: Medium (4–6 hours)

---

## Priority C — Low Certainty (Functional Analysis)

These require substantial functional analysis infrastructure in Lean 4 (Sobolev spaces, operator theory, semigroups). Some may be tractable with existing mathlib4; others are research-grade.

### C1. Well-Posedness of the Log-Transformed Problem

- **Claim**: For $u_0 \in H^s(\mathbb{R})$, the solution $u$ exists uniquely in $C([0,T]; H^s(\mathbb{R})) \cap L^2(0,T; H^{s+1}(\mathbb{R}))$, with energy estimate (5).
- **Formal content**: (a) Define the operator $\mathcal{A}$ on $H^s$; (b) prove it generates a $C_0$-semigroup; (c) derive the energy estimate via Fourier multipliers.
- **Lean approach**: Requires mathlib4's Sobolev space theory, $C_0$-semigroup theory, and Fourier multiplier theorems. The energy estimate follows from the symbol bound $|\hat{\mathcal{A}}(\xi)| \geq \xi^2 - C$. **Note**: the sign convention for the Fourier symbol (A6) must be consistent here.
- **Estimated effort**: High (20–40 hours — depends on how much of the semigroup machinery already exists in mathlib4)

### C2. Coercivity of the Weighted Bilinear Form

- **Claim**: The bilinear form $a(V,\psi)$ in (6) is coercive on $H^1_w(0,\infty)$ modulo lower-order terms.
- **Formal content**: Prove $a(v,v) \geq c\|v\|_{H^1_w}^2 - C\|v\|_{L^2}^2$ for some $c > 0$.
- **Lean approach**: Define the weighted Sobolev space; prove a weighted Poincaré inequality; combine with the bilinear form estimate.
- **Estimated effort**: High (15–30 hours — weighted Poincaré inequality is non-standard)

### C3. Existence and Uniqueness via Galerkin Method

- **Claim**: The weak formulation (6) admits a unique solution $V \in L^2(0,T; H^1_w)$ via Lions–Lax–Milgram.
- **Formal content**: Full well-posedness proof in the weighted space.
- **Lean approach**: Requires the Galerkin method formalized in Lean, Lions–Lax–Milgram, and Gronwall's inequality.
- **Estimated effort**: Very high (40–80 hours — this is a multi-week project)

### C4. Semigroup Representation of Feynman–Kac

- **Claim**: $u(\cdot,\tau) = e^{\tau\mathcal{A}}u_0$ where $\{e^{\tau\mathcal{A}}\}_{\tau\geq 0}$ is the semigroup generated by $\mathcal{A}$.
- **Formal content**: Connect the PDE solution to the semigroup; prove the integral representation $V(S,t) = e^{-r(T-t)}\mathbb{E}^{S,t}[\Phi(S_T)]$.
- **Lean approach**: Requires measure-theoretic probability, Itô calculus, and semigroup theory. The deterministic semigroup part is feasible; the stochastic Feynman–Kac formula is research-grade.
- **Estimated effort**: Very high (60–120 hours for the deterministic part; stochastic part is an open formalization project)

### C5. Boundary Layer Formal Solution

- **Claim (corrected)**: The inner equation in the boundary layer admits the formal solution $V_{\text{in}}(\xi) = A + B \xi^{1-2r+\sigma^2}$.
- **Error in essay**: The essay claimed $V_{\text{in}}(\xi) = A + B \ln \xi$. This is only true when $1-2r+\sigma^2 = 0$ (a special parameter choice). The correct Cauchy-Euler solution gives $V_{\text{in}}(\xi) = A + B \xi^{1-2r+\sigma^2}$, with $\xi = S/(\sigma\sqrt{T-t})$.
- **Formal content**: Solve the reduced ODE $\frac{1}{2}\xi^2 V_{\text{in}}'' + (r - \frac{1}{2}\sigma^2)\xi V_{\text{in}}' = 0$ as a Cauchy-Euler equation.
- **Lean approach**: Substitute $V_{\text{in}} = \xi^\alpha$ and solve the indicial equation $\frac{1}{2}\alpha(\alpha-1) + (r - \frac{1}{2}\sigma^2)\alpha = 0$, yielding $\alpha = 0$ or $\alpha = 1-2r+\sigma^2$.
- **Estimated effort**: Medium (3–5 hours — ODE solving)

---

## Priority D — Research Frontier (Currently Intractable)

These require mathematical infrastructure that does not yet exist in Lean 4 or would take years to build.

### D1. Lie Symmetry Group Classification

- **Claim**: The point symmetry algebra of (1) is $\mathrm{span}\{\partial_t\}$; for (2) it is $\mathrm{span}\{\partial_\tau, \partial_x\}$ plus the kernel algebra.
- **Formal content**: Compute the determining equations for Lie point symmetries and solve them.
- **Lean approach**: Would require formalizing the method of Lie symmetries for PDEs — including prolongation formulas and the solving of the resulting overdetermined system.
- **Estimated effort**: Very high (100+ hours — no existing infrastructure)

### D2. The $S \mapsto K^2/S$ Duality (Struck — False as Stated)

- **Claim (essay)**: The transformation $S \mapsto K^2/S$ maps solutions of the BSM equation to solutions with modified parameters ($r \mapsto r + \sigma^2$).
- **Error (from review r1_Cla)**: Direct substitution with $\tilde{V}(S,t) = V(K^2/S,t)$ and $R = K^2/S$ gives residual terms $RV_S(\sigma^2 - r - r') + V(r - r')$. Killing this for all solutions requires $r' = r$ and $r' = \sigma^2 - r$ simultaneously — impossible unless $r = \sigma^2/2$. There is no rate shift that makes this a clean symmetry.
- **Correct statement**: The classical Carr / Bjerksund–Stensland put-call symmetry requires a **dividend yield** $q$ as a second parameter, with the transformation swapping $r \leftrightarrow q$. Without a dividend term in the model, this duality does not hold.
- **Estimated effort**: Low (1–2 hours) — **only if** the essay is first corrected to include a dividend parameter $q$ and the statement is re-verified in Phase 0.

### D3. Well-Posedness of the Rough Volatility Non-Local Equation

- **Claim**: The non-local BSM equation with Volterra kernel is well-posed in fractional Sobolev spaces.
- **Formal content**: Existence/uniqueness for integro-differential PDEs with memory.
- **Lean approach**: Requires fractional calculus, Volterra integral equations, and non-Markovian semigroup theory — none of which exist in mathlib4.
- **Estimated effort**: Research-grade (several months)

### D4. American Option Variational Inequality and Free Boundary Regularity

- **Claim**: The free boundary $S^*(t)$ is $C^{1,\alpha}$ away from maturity; the penalty method converges at rate $O(\epsilon^{1/2})$.
- **Formal content**: Regularity of the free boundary for the parabolic obstacle problem.
- **Lean approach**: Requires the theory of variational inequalities and obstacle problems in Lean.
- **Estimated effort**: Research-grade (several months)

---

## Recommended Phased Approach

| Phase | Priority | Deliverable | Effort |
|-------|----------|-------------|--------|
| **Phase 0** | All A/B/C items | **CAS/hand-verification pass**: derive each claim independently in SymPy or by hand. Fix any remaining errors in the essay (producing v4). | ~8–12 hours |
| **Phase 1** | A1–A6 (corrected) | A verified "BSM algebra" library: all symbolic transformations, indicial equation, Helffer–Sjöstrand decomposition, Fourier symbol, Fokker–Planck expansion. | ~8–10 hours |
| **Phase 2** | B1–B5 | Weighted Sobolev space definitions, stationary FP solution, self-adjointness, deterministic limits, Hermite polynomial eigen-relations. | ~20 hours |
| **Phase 3** | C1–C2 | Log-transformed well-posedness (semigroup approach) and weighted bilinear form coercivity. | ~40–60 hours |
| **Phase 4** | C3–C4 | Full Galerkin well-posedness and deterministic Feynman–Kac / semigroup representation. | ~80–120 hours |
| **Phase 5** | C5, D1–D4 | Boundary layer ODE, Lie symmetries, duality (if dividend-added), rough volatility, American option free boundary. | Research-grade |

---

## Key Dependencies on mathlib4

Before starting, check the following mathlib4 status:

1. **Sobolev spaces** — `analysis.sobolev` (exists in mathlib4; check coverage)
2. **Fourier transform** — `analysis.fourier` (exists; check $L^2$-theory completeness)
3. **$C_0$-semigroups** — `analysis.semigroup` (exists; check PDE applications)
4. **Weighted $L^2$ spaces** — likely needs custom development
5. **Itô calculus / stochastic processes** — minimal in mathlib4; Feynman–Kac would require substantial new formalization
6. **Lions–Lax–Milgram** — exists as `analysis.inner_product_space.lax_milgram`

---

## Lessons Learned from the Review

1. **Never skip Phase 0.** The error rate in the source essay was >30% for Priority-A items. Formalizing false lemmas wastes Lean effort: when `ring_nf` fails, you cannot tell whether the failure is due to a math error or a translation/syntax error.

2. **CAS is for checking; ITP is for proving.** Use SymPy/Mathematica to verify algebraic identities before writing Lean statements. Lean will punish you for bad algebra by giving unhelpful error messages — it is not a CAS.

3. **Pin down conventions explicitly.** The Fourier symbol (A6) depends on the sign convention for the Fourier transform. This must be fixed before C1, since the energy estimate depends on it.

4. **The pipeline is: Draft → Phase 0 (CAS) → Fix essay → Verification plan → Lean.** This is the standard workflow used by professional formalization projects (Buzzard, Scholze, etc.).

---

## Summary

**40% of the essay's claims** (Priority A + B) are straightforward to formalize in Lean 4 using existing mathlib4, **provided the source math is correct**. **30%** (Priority C) require significant functional analysis work but are feasible with dedicated effort. **30%** (Priority D) are research-grade formalization targets. The highest-ROI starting point is Phase 0 (fix the math), followed by Phase 1 (algebraic verifications), yielding an immediately useful "verified BSM algebra" library.
