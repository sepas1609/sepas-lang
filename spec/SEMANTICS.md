# SEPAS Formal Mathematical & Operational Semantics v1.0

## 1. Phenomenon Graph Representation
A compiled SEPAS `REALM` lowers into a Phenomenon Graph $\mathcal{G} = (\mathcal{V}, \mathcal{E}_{\text{sway}}, \mathcal{E}_{\text{pact}}, \mathcal{E}_{\text{pass}}, \mathcal{W}, \mathcal{O}, \mathcal{R})$ where:
- $\mathcal{V} = \mathcal{V}_{\text{fixed}} \cup \mathcal{V}_{\text{sensed}} \cup \mathcal{V}_{\text{tunable}} \cup \mathcal{V}_{\text{derived}} \cup \mathcal{V}_{\text{observed}}$ is the set of Seps normalized to canonical SI units, with state vector $\mathbf{x} \in \mathbb{R}^n$.
- $\mathcal{W} = \{ g_k(\mathbf{x}) \le 0 \}_{k=1}^{m}$ is the set of hard `WALL` invariants.
- $\mathcal{E}_{\text{pact}} = \{ h_j(\mathbf{x}) = 0 \}_{j=1}^{p}$ is the set of simultaneous `PACT` equalities.
- $\mathcal{E}_{\text{sway}}$ defines continuous couplings $s_e(\mathbf{x})$ (analytic or physics-constrained empirical surrogates $\hat{f}_e(\mathbf{x})$).
- $\mathcal{O} = \{ (\phi_\ell(\mathbf{x}), w_\ell, \text{tier}_\ell) \}$ is the lexicographically tiered set of `STASIS` attractors.

## 2. Static Equilibrium (Stasis) Semantics
At static equilibrium, the **Settler** finds the canonical steady state $\mathbf{x}^*$ solving the tiered constrained minimization problem:
$$\mathbf{x}^* = \arg\min_{\mathbf{x} \in \mathcal{B}} \; \sum_{\ell} \Lambda_{\text{tier}_\ell} \, w_\ell \, \phi_\ell(\mathbf{x}) + \rho_{\text{sway}} \| \mathbf{F}_{\text{sway}}(\mathbf{x}) \|_2^2$$
subject to:
$$h_j(\mathbf{x}) = 0 \quad \forall j \in \mathcal{E}_{\text{pact}}, \qquad g_k(\mathbf{x}) \le 0 \quad \forall k \in \mathcal{W}$$
where $\mathcal{B} = \prod_i [l_i, u_i]$ enforces declared `tunable` bounds, and tier weights satisfy $\Lambda_{\text{primary}} \gg \Lambda_{\text{secondary}} \gg \Lambda_{\text{tertiary}}$ (specifically $10^4, 10^2, 1$ normalized by characteristic variable scales).

### Smooth Pass Blending
Each `PASS` condition $c(\mathbf{x}) < c_0$ with transition width $\delta > 0$ is realized as a $C^\infty$ sigmoidal activation:
$$\sigma_{\text{pass}}(\mathbf{x}) = \frac{1}{1 + \exp\!\left(\frac{c(\mathbf{x}) - c_0}{\delta}\right)}$$
preventing discontinuous chattering during relaxation and continuous integration.

## 3. Continuous-Time Dynamic Relaxation Semantics
When `RHYTHM` forcings $\mathbf{r}(t)$, `ECHO` lags $\tau_e$, or live sensor streams $\mathbf{u}(t)$ are active, the Settler evolves the continuous-time differential-algebraic relaxation system:
$$\tau_i \frac{dx_i}{dt} = \sum_{e \in \text{in}(i)} \text{sgn}(e)\, s_e\!\left(\mathbf{x}(t - \tau_e)\right) - \nabla_{x_i} \Phi_{\text{stasis}}(\mathbf{x}) - \nabla_{x_i} \Psi_{\text{wall}}(\mathbf{x})$$
with projected hard-wall barrier enforcement $\Pi_{\mathcal{W}}(\mathbf{x}(t))$ and algebraic Pact resolution at every integration step (stiff-capable BDF/RK45 adaptive solver).

## 4. First-Class Uncertainty & Conformal Propagation
Each Sep $x_i$ carries an interval $[x_i - \Delta_i, x_i + \Delta_i]$. Output uncertainty is propagated through first-order Jacobian sensitivity plus exact interval arithmetic:
$$\Delta_y = \sum_i \left| \frac{\partial y}{\partial x_i} \right| \Delta_i + \Delta_{\text{epistemic}}$$
If a nominal equilibrium satisfies $g_k(\mathbf{x}^*) \le 0$ but the uncertainty envelope touches or crosses the Wall ($g_k(\mathbf{x}^*) + \Delta_{g_k} > 0$), the Settler emits an **Uncertainty-Wall Proximity Warning** in the equilibrium report and Strain Report.

## 5. Bounded Empirical AI Sways (`learned from`)
An empirical AI Sway fits a physics-constrained surrogate $\hat{f}(\mathbf{z})$ from the declared dataset $\mathcal{D}$:
1. **Monotonicity / Sign Consistency**: Positive Sways (`↗`) enforce non-negative local slope where physically consistent; Negative Sways (`↘`) enforce non-positive slope.
2. **Epistemic Uncertainty & OOD Detection**: Computes split-conformal residual quantile $q_{1-\alpha}$ scaled by Mahalanobis / normalized distance $d_{\text{OOD}}(\mathbf{z})$ from the training hull. When $d_{\text{OOD}} > \tau_{\text{OOD}}$, an **Epistemic Strain Warning** is triggered.
3. **Hard Wall Projection**: Surrogate outputs are always projected onto the feasible `WALL` and `PACT` manifold before influencing any actuator.

## 6. Strain Semantics
If the minimum achievable constraint violation
$$V^* = \max\!\left( \max_k \max(0, g_k(\mathbf{x})), \; \max_j |h_j(\mathbf{x})| \right) > \epsilon_{\text{tol}},$$
the system is declared **Strained**. Rather than failing silently or crashing, the Verifier computes the Irreducible Infeasible Subset (IIS) attribution, reports residuals in the scientist's original units, and computes the minimal perturbation to tunable bounds or assumptions required to restore equilibrium.
