# SEPAS Language Specification v2.0 ("Spectrum")
**Self-Equilibrating Phenomenon Articulation System**
*Profiles: SEPAX (Hardware/Space Fabrics) · SEPIS (Biological/Life-Science Systems)*

---

## 1. Philosophy & Non-Negotiable Invariants

SEPAS is a declarative, reality-first, co-present scientific modeling language designed so domain scientists (aerospace engineers, biochemists, clinicians, materials scientists, climate researchers) can specify, verify, simulate, and deploy autonomous physical and biological systems without writing imperative code.

### 1.1 Banned Von Neumann Constructs
The following tokens and constructs are **statically forbidden** in SEPAS source code and trigger a Scientist-First Diagnostic explaining the declarative alternative:
- Control-flow loops and branches: `for`, `while`, `if`, `else`, `elif`, `switch`, `case`, `break`, `continue`, `goto`, `return`
- Procedural declarations & types: `def`, `fn`, `function`, `class`, `struct`, `int`, `float`, `double`, `bool`, `var`, `let`, `const`
- Exception / imperative syntax: `try`, `catch`, `throw`, `raise`, `=` (assignment), `==`, `!=`, `[]` (array indexing), `;` (statement terminator), `{` and `}` (code blocks).

### 1.2 Co-Presence Principle
Every declaration inside a `REALM` exists **simultaneously**. There is no sequential execution order: declaration order does not alter mathematical semantics. All numerical relaxation, equilibrium solving, stiffness handling, and memory layout belong exclusively to the compiler and **Settler** runtime.

---

## 2. Lexical Structure & Dual-Input Glyph System

### 2.1 Indentation & Layout Sensitivity
SEPAS is line- and indentation-oriented (2-space canonical indentation, tabs rejected with a clear diagnostic). Comments start with `--` or `#` (except `##` which is the ASCII alias for `◫` Field) and run to end-of-line. Blank lines are preserved in the Lossless CST.

### 2.2 Canonical Unicode Glyphs & ASCII Aliases
Every Unicode glyph has an exact, bijective ASCII alias. Both parse to the identical AST node and can be interconverted losslessly via `sepas fmt --unicode` or `sepas fmt --ascii`.

| Concept | Canonical Unicode | ASCII Alias | Semantic Role |
|---|---|---|---|
| **Sep** | `◎` | `@` or `SEP` | Real presence, quantity, signal, or substance with units & mode |
| **Positive Sway** | `↗` | `~+>` | Continuous driving, catalytic, feeding, or amplifying influence |
| **Negative Sway** | `↘` | `~->` | Continuous draining, inhibiting, damping, or consuming influence |
| **Bidirectional Pact** | `⇄` | `<=>` | Simultaneous two-way exchange, conservation, or equilibrium law |
| **Identity Pact** | `≡` | `===` | Exact simultaneous algebraic, structural, or stoichiometric identity |
| **Pass** | `⫶` | `|||` | Continuous/smooth phase boundary or operating regime shift |
| **Wall** | `⊘` | `!!` | Hard physical, thermal, biological, safety, or ethical impossibility |
| **Stasis** | `✦` | `**` | Target equilibrium, steady-state attractor, or Pareto objective |
| **Field / Space** | `◫` | `##` | Spatial continuum, compartment, membrane, vessel, or reference domain |
| **Rhythm / Pulse** | `∿` | `~~` | Cyclic forcing, orbital window, circadian pulse, or disturbance |
| **Echo / Lag** | `⤺` | `<<~` | Transport delay, incubation lag, or thermal/mechanical hysteresis |
| **Uncertainty** | `±` / `~` | `+/-` / `~` | Measurement tolerance, interval bound, or conformal confidence band |
| **Bridge / Link** | `⇌` | `<>` | Coupling boundary transferring Seps across two distinct `REALM`s |
| **Observe** | `◉` | `(?)` | Derived telemetry quantity or spatial operator readout |
| **Feedback** | `⟳` | `<~>` | Closed-loop regulation toward a target setpoint |
| **Envelope** | `⬡` | `<<>>` | Two-sided safety operating band |
| **Spectrum** | `◇` | `*?*` | Declarative parameter sweep axis (`EXPLORE`) |
| **Pulse-Step** | `⇢` | `-->` | Range increment operator for `EXPLORE` sweeps |
| **Assimilation** | `≋` | `~~=` | Live CSV data stream fused into a Sep Vessel (`ASSIMILATE`) |

---

## 3. Core Language Constructs

### 3.1 Realm Header & Scientific Provenance
A `.sepas` file declares one or more `REALM` blocks. Optional structured metadata attaches provenance directly to the realm or individual laws:
- `DOMAIN <domain-tag>` (e.g., `astro-life-support`, `synthetic-biology`, `materials-capture`)
- `PROFILE <SEPAS|SEPAX|SEPIS>`
- `FRAME <FrameName>` (default coordinate frame for Seps in this realm)
- `AUTHOR <text>`, `SOURCE <text>`, `ASSUMPTION <text>`, `EVIDENCE <text>`
- `DRAW FROM <module_path>` (imports Seps, Pacts, Walls, or constants from `std/` or sibling realms)

### 3.2 Seps (`◎` / `@` / `SEP`)
A **Sep** declares a measurable physical or biological entity:
```sepas
◎ Cabin_Oxygen   in percent           sensed live
◎ LED_Aux_Light  in watts per m2      tunable 0 to 400
◎ Algae_Biomass  in grams per liter   around 1.8 ± 0.1
◎ Nominal_Temp   in celsius           fixed 22.0
◎ Power_Draw     in watts             derived
◎ Flow_Velocity  in meters per second in frame Body   measured 1.2 ± 0.05
```
Supported **Modes**:
- `sensed live` — Streaming external sensor input (optionally with nominal default `around X ± Y`).
- `measured [X [± Y]]` — Observed laboratory/field measurement with uncertainty.
- `tunable A to B [starting at C]` — Actuator or free equilibrium variable bounded by `[A, B]`.
- `fixed X [± Y]` — Constant physical parameter or boundary condition.
- `derived` — Determined algebraically by an Identity Pact (`≡`) or steady-state balance.
- `observed` — Read-only output state tracked by the Settler.

Uncertainty quantifiers: `around X ± Y`, `within A to B`, `with P percent confidence`, `bounded by A to B`.

### 3.3 Fields & Spatial Compartments (`FIELD` / `◫`)
Declare spatial continuums, compartments, membranes, or vessels without finite-difference loops:
```sepas
FIELD
  ◫ Plasma_Channel   across 0 to 50 millimeters   segments 10
  ◫ Filtrate_Chamber across 0 to 50 millimeters   segments 10
  ◫ Membrane_Barrier between Plasma_Channel and Filtrate_Chamber   gradient diffusive
```

### 3.4 Sways (`SWAY`)
Sways describe continuous directional influences (`↗` positive, `↘` negative) with optional coupling strength (`by <expr>`), transport lag (`lagged <duration> ⤺`), spatial gradient (`across <field>`), or data-driven empirical learning (`learned from <dataset.csv> [within <A> to <B>]`):
```sepas
SWAY
  Solar_Flux + LED_Aux_Light   ↗   Algae_Biomass      learned from dome_trials.csv
  Algae_Biomass                ↘   Crew_Exhale_CO2    by 120.0   lagged 12 minutes ⤺
  Algae_Biomass                ↗   Cabin_Oxygen       by 0.8
```

### 3.5 Pacts (`PACT`)
Pacts declare simultaneous structural identities (`≡`) or bidirectional equilibrium/exchange laws (`⇄`), plus optional coordinate-frame transforms (`transforms <FrameA> to <FrameB>`):
```sepas
PACT
  Power_Draw       ≡   LED_Aux_Light * 1.2 + Vent_Valve * 1.5
  Oxygen_Release   ⇄   Crew_Exhale_CO2   by 0.0025
```

### 3.6 Conservation & Stoichiometry (`CONSERVE`, `REACTION`)
Declarative atomic/mass/energy conservation verified statically by the stoichiometric balance analyzer:
```sepas
CONSERVE
  REACTION   CO2 + 4 H2  ⇄  CH4 + 2 H2O   rate Sabatier_Rate
  MASS       Inlet_Mass  ≡  Outlet_Mass + Stored_Mass
```

### 3.7 Passes (`PASS` / `⫶`)
Smooth or hysteretic operating regime transitions. Inside a `PASS` block, domain scientists specify natural-language actions (`sustains`, `opens`, `boosts`, `dampens`, `holds`) or regime-specific Sways/Stasis adjustments. Optional `across transition width <qty>` sets the sigmoidal blending half-width to eliminate chatter:
```sepas
PASS
  Solar_Flux below 50 watts per m2   across transition width 10 watts per m2   ⫶   Lunar_Night
    LED_Aux_Light   sustains   Cabin_Oxygen
```

### 3.8 Walls (`WALL` / `⊘`)
Hard physical, thermal, biological, safety, or ethical invariants. The Settler MUST NEVER violate a `WALL`; if no feasible point satisfies all `WALL`s, the Settler halts equilibrium acceptance and emits a **Strain Report**.
```sepas
WALL
  ⊘ Cabin_Oxygen below 19.5 percent    because hypoxia_limit
  ⊘ Cabin_Oxygen above 23.5 percent    because fire_hazard
```

### 3.9 Stasis (`STASIS` / `✦`)
Prioritized equilibrium targets (`primary`, `secondary`, `tertiary`, `balanced with <weight>`):
- `held near <qty>` (quadratic/Huber attractor around target)
- `held below <qty>` / `held above <qty>` (one-sided soft target)
- `minimized` / `maximized` (directional objective)

### 3.10 Rhythms (`RHYTHM` / `∿`) & Drift (`DRIFT`)
Declarative temporal phenomena without loops:
```sepas
RHYTHM
  ∿ Solar_Flux   period 90 minutes   amplitude 680 watts per m2   baseline 680 watts per m2   phase 0 radians
  ∿ Catalyst_Activity   drift -0.002 per hour
```

### 3.11 Bridges (`BRIDGE` / `⇌`)
Couples boundary Seps across two distinct `REALM`s with automatic unit and frame verification:
```sepas
BRIDGE
  Thermal_Realm.Radiator_Heat   ⇌   Power_Realm.Waste_Heat
```

### 3.12 Probes (`PROBE` / `WHAT IF`)
Declarative stress-test scenarios embedded directly in `.sepas` files:
```sepas
PROBE  Solar_Eclipse_Blackout
  WHAT IF  Solar_Flux is 0 watts per m2
  EXPECT   Cabin_Oxygen above 19.5 percent
  EXPECT   no wall violated
```

---

## 4. Determinism & Reproducibility Guarantees
Every SEPAS compilation and Settler run is deterministic given identical source, libraries, datasets, numerical tolerance profile, and seed. All runs emit a cryptographic **Experiment Receipt** (`.sepas.receipt.json`) verifiable offline via `sepas verify-receipt`.

---

## 5. v2.0 "Spectrum" Extensions

- **Dual-Mode Resonance Tracer (`sepas-debug`):** Debugs identically from raw `.sepas` source (`ResonanceDebugger.from_source`, retaining source line/column attribution and paste-ready `.sepas` repair snippets) or from compiled `.sepc` Harmonic Seals (`ResonanceDebugger.from_seal`, zero source required). Supports C1 multi-Sep Auto-Heal, C2 Seal Diff (`--diff`), C3 Tornado Trace, C4 Causal Bloom, C5 What-If Matrix, C6 deterministic Worst-Case Search, C7 Gradient Rose, C8 Convergence Trace, C9 repair snippet export, C10 Pulse Record export, and `--interactive` sessions.
- **Spectrum Sweep (`EXPLORE` / `◇` + `⇢`):** Declarative multi-axis parameter sweeps evaluated directly on the native VM (`./bin/sepas explore`).
- **Scenario Constellation (`SCENARIOS`):** Named declarative operating overlays (`--scenario`).
- **Assimilation Stream (`ASSIMILATE` / `≋`):** Exponentially decayed streaming weighted least-squares fusion from CSV datasets.
- **Sensitivity Prism (`SENSITIVITY`):** Normalized influence ranking across Walls and Targets (`./bin/sepas sensitivity`).
- **Pareto Cascade (`PARETO frontier on N points`):** Multi-objective trade-off frontier inside `STASIS`.
- **Realm Visibility & Aliasing:** `PUBLIC` / `PRIVATE` Sep visibility and `DRAW FROM <path> AS <alias>`.
- **Full SI Prefixes & Frame Transforms:** yocto through yotta, currencies, counts, radiology/food/propulsion units, and `scalar` / `inertial` / `body` / `world` / `rotating` / `orbital` frame transforms.
- **Equilibrator Core N0–N10:** Adaptive Augmented-Lagrangian + L-BFGS relaxation, multi-start basin certificates, sparse CSR 1D/2D field solver, warm-start cache, Dormand-Prince trajectory integrator, scrambled LHS/MC uncertainty veils, tolerance profiles (`strict` / `balanced` / `fast`), deterministic parallel settle, and SHA-256 Vitals digests.
