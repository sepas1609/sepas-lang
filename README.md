<div align="center">

# SEPAS

**Self-Equilibrating Phenomenon Articulation System**

*A declarative, physics-native, reality-first programming language for scientists, engineers, and safety-critical systems — zero loops, zero branches, zero imperative assignments, zero external dependencies.*

[![Version](https://img.shields.io/badge/version-2.0.0%20Spectrum-0284c7?style=flat-square)](docs/CHANGELOG.md)
[![Tests](https://img.shields.io/badge/tests-104%2F104%20passing-059669?style=flat-square)](#verification--quality-seals)
[![Runtime](https://img.shields.io/badge/dependencies-zero%20external-0f766e?style=flat-square)](#quick-start)
[![Glyphs](https://img.shields.io/badge/syntax-19%20bijective%20glyphs-7c3aed?style=flat-square)](#the-19-glyph-alphabet)
[![Charts](https://img.shields.io/badge/observatory-14%20SVG%20charts%20%2B%20dials-d97706?style=flat-square)](#harmonic-observatory--native-gui-workbench)
[![Security](https://img.shields.io/badge/security-hardened%20local%20sandbox-dc2626?style=flat-square)](#security-architecture)
[![License](https://img.shields.io/badge/license-Apache--2.0%20%2F%20MIT-475569?style=flat-square)](LICENSE)

[Why SEPAS?](#why-sepas-exists) · [GUI Tour](#visual-feature-tour-live-sepas-gui-screenshots) · [Quick Start](#quick-start) · [Workflow](#end-to-end-workflow) · [Features & Usability](#feature-matrix--usability-guide) · [Domains](#domains-where-sepas-excels) · [Comparisons](#comparisons-with-existing-languages) · [Security](#security-architecture) · [Docs](#documentation)

</div>

---

SEPAS (**2.0.0 "Spectrum"**) is an original programming language where real-world physical, biological, electrical, and engineering systems are declared as simultaneous **Realms** of quantities (**Seps**), laws (**Pacts**), continuous influences (**Sways**), hard safety invariants (**Walls**), and equilibrium objectives (**Stasis**).

Instead of writing fragile step-by-step control flow (`for`, `while`, `if`, mutable variables), you articulate **what must remain true in reality**. The compiler enforces **SI dimensional algebra**, **affine temperature offsets**, **coordinate-frame safety**, and **chemical stoichiometry** statically — then **Crystalizes** verified `.sepas` source into SHA-256-sealed `.sepc` **Harmonic Seals** executed by the standalone `sepas-vm` Equilibrator Core.

> **Architecture Honesty & Bootstrap Status (Stage-0 → Stage-2):**
> - The full SEPAS v2.0 workbench (`src/sepas/*.sepk`, `tests/*.sept`, `bin/sepas-boot`) is currently a **Stage-0 host implementation written in Python 3 stdlib** (loaded via `SepasKernelFinder`), with thin Bash launchers (`bin/*`), a localhost web GUI (`HTML/CSS/JS/SVG`), and JSON VS Code tooling — just like Rust bootstrapped in OCaml and Go bootstrapped in C.
> - **Option B (Live Raw Machine-Code VM):** [`native/arm64_hex_vm/sepas-core-arm64`](native/arm64_hex_vm/README.md) is a **genuine, verified 176-instruction (704-byte) hand-encoded ARM64 Mach-O executable** (documented in hex and octal in [`sepas_core_arm64.hex`](native/arm64_hex_vm/sepas_core_arm64.hex)) with **zero Python, zero C, zero Bash, and zero `bl`/`blr` libc calls** — executing `.sepc0` bytecode directly on Apple Silicon via Darwin `svc #0x80` syscalls.
> - **Option D (`SEPAS-Meta` Self-Hosting Spec):** [`spec/SEPAS_META_SPEC.md`](spec/SEPAS_META_SPEC.md) defines the minimal procedural bootstrap language (`.sepm` → `.sepc0`) cleanly separated from pure declarative `.sepas` Realms, with runnable programs under [`meta/`](meta/).

---

## Why SEPAS Exists

Most programming languages model *machine instructions* first and force humans to manually translate physical laws into loops, mutable counters, brittle unit conversions, and print-statement debugging.

SEPAS flips that model across **every stage of the stack**:

| Stage | Conventional Languages | SEPAS v2.0 "Spectrum" |
|---|---|---|
| **Syntax** | Imperative control flow (`for`, `if`, `=`, `[]`) | Pure declarative Realms with **19 bijective Unicode / ASCII glyphs** |
| **Type Safety** | `float` lets you add meters to seconds silently | Static **7-tuple SI dimensional algebra**, affine temperature (`°C`/`K`/`°F`), frame transforms & stoichiometry |
| **Safety Limits** | Runtime `assert` crashes after bad state happens | First-class **Walls (`⊘`)** and **Envelopes (`⬡`)** enforced natively inside the Equilibrator solver |
| **Compilation** | Unverified scripts or opaque machine binaries | **Crystalizer (`sepasc`)** emits deterministic, zlib-compressed, **SHA-256-sealed `.sepc` Harmonic Seals** |
| **Execution** | Sequential step-by-step state mutation | **Equilibrator Core (N0–N10)** solves simultaneous equilibrium with uncertainty propagation & basin checks |
| **Debugging** | Line-by-line breakpoints & `print()` guesses | **Dual-Mode Resonance Tracer** debugs from **raw `.sepas` source OR compiled `.sepc` seals** with Auto-Heal |
| **Outputs** | Plain text numbers or generic bar charts | **Harmonic Observatory**: role-shaped interactive SVG dials, Gaussian lenses, resonance orbs, live ripple sliders & unit pills |
| **Verification** | "It ran on my laptop once" | Tamper-evident **Experiment Receipts** (`verify-receipt`) + **104/104** automated fortress tests |

---

## Visual Feature Tour (Live `sepas-gui` Screenshots)

Every screenshot below was captured directly from the live local `sepas-gui` workbench (`./bin/sepas-gui`, zero CDNs, zero external libraries).

### 1. Newcomer Startup Guide & Clean Workspace
<p align="center">
  <img src="https://raw.githubusercontent.com/sepas1609/sepas-spectrum-v2/readme-assets/images/01_startup_guide.png" alt="SEPAS Startup Guide and Clean Workbench" width="100%">
</p>

- **Focused feature:** First-time **Startup Guide (`Start Here`)**, multi-tab navigation, and one-click file controls (**New**, **Save**, **Download `.sepas`**, **Download `.sepc`**).
- **Why it matters:** A newcomer immediately understands the 3-step workflow, every toolbar button, every file extension (`.sepas`, `.sepc`, Receipt), and the exact Terminal commands to run downloaded files **without reopening the GUI**. The bottom-right **`◎ Glyphs`** pill keeps the top bar uncluttered until syntax help is needed.

---

### 2. Harmonic Observatory — Role-Native Interactive Variable Pictograms
<p align="center">
  <img src="https://raw.githubusercontent.com/sepas1609/sepas-spectrum-v2/readme-assets/images/02_harmonic_observatory.png" alt="Harmonic Observatory with Interactive Variable Instruments" width="100%">
</p>

- **Focused feature:** **Harmonic Observatory** (`Settle & Observatory` tab) — replacing plain numeric dumps with physical, role-shaped SVG instruments unique to SEPAS.
- **What each instrument represents:**
  - **Master Harmony Core Ring (`100% HARMONY`):** Live composite score combining safe Walls, satisfied Pacts, and calm Seps.
  - **Gaussian Uncertainty Lens (`Ambient_Temp · MEASURED`):** Filled probability bell curve with `±0.5 · 95%` confidence whiskers.
  - **220° Radial Control Dial (`Heater_Duty · TUNABLE`):** Rotating needle inside `[0 .. 100]` (`48% span`) paired with a live drag-slider directly below.
  - **Hexagonal Anchor Seal (`Temp_Gain`, `Max_Safe_Temp · FIXED`):** Locked constant badge showing how many downstream Seps depend on it.
  - **Concentric Resonance Wave Orbs (`Chamber_Temp`, `Thermal_Headroom · DERIVED`):** Causal nodes with clickable upstream/downstream pills (`← Ambient_Temp`, `→ Thermal_Headroom`).
  - **Unit Converter Pills (`celsius ⇄`, `percent ⇄`, `kelvin ⇄`):** Click any pill to cycle exact SI/imperial conversions powered by `sepas.units.parse_unit` (converting value, uncertainty, and bounds together).

---

### 3. Live Causal Ripple Inspector & Wall Margin Compass
<p align="center">
  <img src="https://raw.githubusercontent.com/sepas1609/sepas-spectrum-v2/readme-assets/images/03_whatif_ripple_and_walls.png" alt="Live What-If Ripple Inspector and Wall Margin Compass" width="100%">
</p>

- **Focused feature:** Clicking any instrument card opens the **Causal Ripple Inspector** alongside the **Wall Margin Compass** and **Realm Topology Diagram**.
- **How to use it:** Drag the slider or enter a value (`Heater_Duty = 50 percent`) and press **Pulse**. SEPAS computes the exact counterfactual equilibrium without modifying your source file — showing every affected Sep (`Chamber_Temp 31.534 → 32 celsius`, `Thermal_Headroom 6.4656 → 6 kelvin`), Wall margin shifts (`Safe_Thermal_Band_low: 7.5344 → 8 celsius`), a **Jump to Line N** button, and color-coded headroom bars across every safety Wall.

---

### 4. Floating 19-Glyph Dock (`Ctrl+G`) & Non-Overlapping Topology (`Abyss Dark`)
<p align="center">
  <img src="https://raw.githubusercontent.com/sepas1609/sepas-spectrum-v2/readme-assets/images/04_dark_theme_glyph_dock.png" alt="Abyss Dark Theme with Floating Glyph Dock and Topology Diagram" width="100%">
</p>

- **Focused feature:** On-demand **Floating 19-Glyph Dock** (`Ctrl+G` / `Cmd+G`) with live search filter + dynamic **non-overlapping SVG Phenomenon Graph** rendered in **Abyss Dark**.
- **Why it matters:** Instead of cluttering the top of the screen with a permanent horizontal symbol bar, glyphs float in only when requested (or inline by typing `/` inside the editor). The topology graph dynamically spaces nodes using a clean circular or multi-column layout so blocks stay legible and never overlap.

---

### 5. Live Error Line Highlighter & Scientist-First Diagnostics (`SEP205`)
<p align="center">
  <img src="https://raw.githubusercontent.com/sepas1609/sepas-spectrum-v2/readme-assets/images/05_live_error_highlighter.png" alt="Live Error Line Highlighter flagging unit mismatch on line 32" width="100%">
</p>

- **Focused feature:** Synchronized line-number gutter + glowing highlight backdrop fed by structured `diagnostic_items` from the compiler.
- **What you are seeing:** Adding `5.0 meters` to `Ambient_Temp` (`celsius`) is caught statically at compile time. Line `32` lights up with a crimson band and clickable gutter dot (`● 32`), a clickable diagnostic chip appears below the editor, and the right pane displays exact `SEP205` plain-English guidance and a suggested fix — preventing silent dimensional bugs before execution.

---

### 6. Accessible Multi-Theme Console (`Cosmic Violet`)
<p align="center">
  <img src="https://raw.githubusercontent.com/sepas1609/sepas-spectrum-v2/readme-assets/images/06_cosmic_violet_observatory.png" alt="Cosmic Violet Theme on the Harmonic Observatory" width="100%">
</p>

- **Focused feature:** **6 persistent themes** (`Crystal Light`, `Abyss Dark`, `Forest Sage`, `Solar Amber`, `Cosmic Violet`, `Paper Classic`) saved automatically in `localStorage`.
- **Why it matters:** High-contrast palettes keep code, error lines, radial dials, Gaussian lenses, and Wall clearance bars comfortable to read in bright labs, projectors, or low-light sessions.

---

## End-to-End Workflow

```mermaid
flowchart TD
    A["Write or Generate Realm (.sepas)<br/>Floating Glyph Dock / Inline '/' / Builder / Editor"] --> B["Static Frontend (Lexer → CST → Analyzer)<br/>Rejects Imperative Code · Checks SI Units, Frames & Stoichiometry"]
    B -->|Errors Found| B1["Live Error Line Highlighter<br/>Glowing Gutter Dots · Click-to-Jump Diagnostic Chips"]
    B1 --> A
    B -->|Verified| C["Phenomenon Graph IR (PGIR)<br/>Symbolic Jacobians · Structural & DOF Analysis"]
    C --> D["Crystalizer (sepasc)<br/>Deterministic SHA-256 Sealed Bytecode (.sepc)"]
    C --> E["Multi-Target Exporters<br/>SVG · DOT · SBML · SPICE · JSON · C99 · Python"]
    D --> F["Native VM (sepas-vm) + Equilibrator Core<br/>Constrained Equilibrium · Uncertainty Veils · Trajectory · Pareto"]
    F --> G["Harmonic Observatory (sepas-gui)<br/>Radial Dials · Gaussian Lenses · Resonance Orbs · Unit Pills · Wall Compass"]
    D --> H["Dual-Mode Resonance Tracer (sepas-debug)<br/>Raw .sepas OR Zero-Source .sepc · Auto-Heal · Seal Diff"]
    F --> I["Experiment Receipt (.receipt.json)<br/>Offline SHA-256 Proof · verify-receipt · Offline HTML Snapshot"]
    G --> I
```

### Typical User Workflow (GUI or Terminal)

1. **Create** a Realm via `New`, an example from `examples/`, the 7-Step **Realm Builder**, or typing directly with `Ctrl+G` / inline `/`.
2. **Format** into lossless Unicode glyphs (`Format`) or plain ASCII (`ASCII`) — both parse to the identical AST.
3. **Crystalize (`.sepc`)** to verify syntax, SI units, frames, and stoichiometry and build a SHA-256 Harmonic Seal (any error highlights its exact source line in crimson).
4. **Settle Realm** to compute equilibrium and open the **Harmonic Observatory** — inspect dials, click unit pills to convert (`°C ↔ K ↔ °F`), drag tunable sliders to watch real-time **What-If Ripples**, and check the **Wall Margin Compass**.
5. **Trace & Prove** via **Resonance Tracer** (causal blame + Auto-Heal repair plans), **Probes** (`WHAT IF` / `EXPECT`), and **Prove** (formal Wall certificates).
6. **Save, Export & Run Anywhere** — download `.sepas` source, `.sepc` bytecode, or a self-contained offline HTML Observatory snapshot, then run `.sepas` or `.sepc` directly from Terminal without opening the GUI.

---

## Quick Start

No package manager, virtual environment, or internet connection required:

```sh
# 1. Verify the entire language & test suite (104/104 tests)
./bin/sepas-boot test

# 2. Launch the upgraded Native GUI Workbench (with Startup Guide + Observatory)
./bin/sepas-gui

# 3. Run headless GUI self-test
./bin/sepas-gui --self-test

# 4. Check a flagship Realm (syntax, SI units, frames, stoichiometry)
./bin/sepas check examples/01_lunar_greenhouse.sepas

# 5. Settle equilibrium and emit a tamper-evident Experiment Receipt
./bin/sepas settle examples/01_lunar_greenhouse.sepas --receipt dome.receipt.json
./bin/sepas verify-receipt dome.receipt.json

# 6. Crystalize (.sepas -> .sepc) and run on the native bytecode VM
./bin/sepasc examples/03_martian_sabatier_isru.sepas -o sabatier.sepc --disasm
./bin/sepas-vm sabatier.sepc --probes

# 7. Run a GUI-downloaded file directly in Terminal (no GUI needed)
./bin/sepas run path/to/your_file.sepas
./bin/sepas run path/to/your_file.sepc

# 8. Dual-Mode Resonance Tracer (raw source OR compiled .sepc)
./bin/sepas-debug examples/08_strain_conflict_demo.sepas
./bin/sepasc examples/08_strain_conflict_demo.sepas -o conflict.sepc
./bin/sepas-debug conflict.sepc --auto-heal
./bin/sepas-debug --interactive conflict.sepc
```

---

## A First Realm

```sepas
REALM   Thermal_Equilibrium_Lab
  DOMAIN   thermo-control

  ◎ Ambient_Temp    in celsius            measured 22.0 ± 0.5
  ◎ Heater_Duty     in percent            tunable 0 to 100
  ◎ Temp_Gain       in kelvin             fixed 20.0
  ◎ Max_Safe_Temp   in celsius            fixed 38.0
  ◎ Chamber_Temp    in celsius            derived

  PACT
    Chamber_Temp    ≡   Ambient_Temp + Heater_Duty * Temp_Gain

  OBSERVE
    ◉ Thermal_Headroom  in kelvin  ≡  Max_Safe_Temp - Chamber_Temp

  FEEDBACK
    ⟳ Heater_Duty  regulates  Chamber_Temp  toward 32.0 celsius

  ENVELOPE
    ⬡ Safe_Thermal_Band  holds  Chamber_Temp  within 24.0 to 38.0 celsius

  STASIS
    ✦ Heater_Duty   minimized   secondary

  PROBE Cold_Room_Check
    WHAT IF Ambient_Temp is 18.0 celsius
    EXPECT Chamber_Temp above 24.0 celsius
    EXPECT no wall violated
```

Notice what SEPAS proves automatically for that 26-line Realm:
- `Ambient_Temp` (`celsius`, affine `+273.15`) + `Heater_Duty` (`percent`, `0.01`) × `Temp_Gain` (`kelvin`, delta) is **dimensionally valid** — adding `meters` triggers exact error `SEP205` on the offending line.
- Clicking `Ambient_Temp`'s unit pill in the Observatory converts `22.0 °C ± 0.5` → `295.15 K ± 0.5` → `71.6 °F ± 0.9` using exact affine/delta temperature algebra.
- Dragging `Heater_Duty` from `47.7%` to `50.0%` ripples `Chamber_Temp` (`31.53 → 32.00 °C`), `Thermal_Headroom` (`6.47 → 6.00 K`), and both `Safe_Thermal_Band` Wall margins live.

---

## Feature Matrix & Usability Guide

### Core Language & Compiler

| Label | Feature | What It Does & How You Use It |
|---|---|---|
| `SYN-01` | **Pure Declarative Realms** | Rejects `for`, `while`, `if`, `def`, `class`, `=`, `{}`, `;`, `[]` (`SEP001–SEP006`) and suggests declarative equivalents. |
| `SYN-02` | **19 Bijective Glyphs** | Every Unicode symbol (`◎`, `≡`, `⊘`, `✦`, `⟳`, …) has an exact ASCII alias (`@`, `===`, `!!`, `**`, `<~>`, …) with lossless round-trip formatting. |
| `TYP-01` | **SI Unit & Affine Algebra** | Checks full yocto–yotta prefixes, derived units, and affine temperature (`°C`/`K`/`°F` absolute vs delta) at compile time. |
| `TYP-02` | **Frames & Stoichiometry** | Prevents mixing coordinate frames without explicit transforms and validates balanced chemical reactions. |
| `CMP-01` | **Crystalizer (`.sepc`)** | Compiles verified PGIR into deterministic, zlib-compressed, **SHA-256-sealed** bytecode bundles. |
| `VM-01` | **Equilibrator Core (N0–N10)** | First-party Augmented-Lagrangian + projected L-BFGS solver, multi-basin checks, 1D/2D fields, Dormand-Prince trajectories, correlated LHS/MC uncertainty veils, and Pareto sweeps. |
| `MOD-01` | **Multi-Realm Composition** | `PUBLIC`/`PRIVATE` visibility, `DRAW FROM ... AS` aliasing, and cross-realm **Bridges (`⇌`)**. |
| `EXP-01` | **Multi-Target Exporters** | Export PGIR to non-overlapping **SVG**, **Graphviz DOT**, **SBML**, **SPICE**, **JSON**, **C99**, and **Python**. |

### Dual-Mode Debugging & Verification

| Label | Feature | What It Does & How You Use It |
|---|---|---|
| `DBG-01` | **Raw-Source Resonance Tracer** | Pinpoints exact line/column blame on `.sepas` files and produces paste-ready repair snippets. |
| `DBG-02` | **Zero-Source `.sepc` Tracer** | Debugs compiled Harmonic Seals **without original source code** using `@slot`/`@chunk` causal sensitivity. |
| `DBG-03` | **Auto-Heal Repair Plans** | Synthesizes minimal 1/2/3-Sep interventions that restore equilibrium when a Realm is strained. |
| `DBG-04` | **Seal Diff & Worst-Case Search** | Compares two `.sepc` binaries (bytes, pulses, equilibria, margins) and searches deterministic boundary failures. |
| `VER-01` | **Probes & Wall Proofs** | Declarative `WHAT IF` / `EXPECT` regression checks and formal Wall proof certificates. |
| `VER-02` | **Experiment Receipts** | Cryptographic SHA-256 execution receipts verified offline via `./bin/sepas verify-receipt`. |

### Harmonic Observatory & Native GUI Workbench (`sepas-gui`)

| Label | Feature | Usability Benefit |
|---|---|---|
| `GUI-01` | **Startup Guide (`Start Here`)** | First-time walkthrough explaining every button, tab, file extension (`.sepas`/`.sepc`/Receipt), Terminal commands, and all 19 glyphs. |
| `GUI-02` | **Harmonic Observatory (Reinvented Resonance Lens)** | Replaces flat text output with a **Master Harmony Core Ring** plus role-native interactive SVG instruments: **220° Radial Control Dials** (`tunable`), **Gaussian Uncertainty Lenses** (`measured`), **Concentric Resonance Wave Orbs** (`derived`), and **Hexagonal Anchor Seals** (`fixed`). |
| `GUI-03` | **Live What-If Ripple Inspector** | Drag any tunable dial slider (60fps needle rotation) or click any card to view real downstream **ripple delta bars**, **Wall margin shifts**, clickable causal link chips (`←`/`→`), and **Jump to Line N**. |
| `GUI-04` | **Interactive Unit Converter Pills** | Click any variable's unit pill (e.g., `celsius ⇄`, `percent ⇄`) to cycle exact SI/imperial conversions powered by `sepas.units.parse_unit` — converting value, uncertainty, and bounds together. |
| `GUI-05` | **Wall Margin Compass** | Human-readable clearance gauge bars (`Safe_Thermal_Band_low`, etc.) color-coded `SAFE`, `UNCERTAINTY HAZARD`, or `BREACHED`. |
| `GUI-06` | **Floating Glyph Dock (`Ctrl+G`)** | Keeps the top bar uncluttered; toggle the bottom-right `◎ Glyphs` pill to search and insert any of the 19 glyphs on demand. |
| `GUI-07` | **Inline `/` Trigger Menu** | Type `/` on any line in the editor (like Notion/Slack) to pick and insert glyphs without lifting your hands from the keyboard. |
| `GUI-08` | **Live Error Line Highlighter** | Pixel-synchronized line-number gutter + glowing crimson/amber line bands with clickable diagnostic chips that jump straight to the offending line and column. |
| `GUI-09` | **Auto-Save Drafts** | Automatically persists unsaved editor code in `localStorage` (`sepas_draft_v2`) with a live timestamp and **Restore Draft / Discard** recovery banner on reload. |
| `GUI-10` | **Multi-Tab Workspace** | Clean separation across `Start Here (Guide)`, `Settle & Observatory`, `Harmonic Seal (.sepc)`, `Resonance Tracer`, `Realm Builder`, `Realm Diff`, `Journal & Receipts`, and `REPL`. |
| `GUI-11` | **6 Accessible Themes** | **Crystal Light**, **Abyss Dark**, **Forest Sage**, **Solar Amber**, **Cosmic Violet**, and **Paper Classic** — persisted in `localStorage`. |
| `GUI-12` | **Working Format / ASCII Toggle** | One-click formatting between Unicode glyphs and ASCII syntax with clear status-pill feedback. |
| `GUI-13` | **New, Save & Download `.sepas` / `.sepc`** | Create custom Realms, save Journal snapshots, and download `.sepas` source or `.sepc` binaries to run directly from Terminal without the GUI. |
| `GUI-14` | **Side-by-Side Realm Diff** | Compare baseline vs. current declarations line-by-line to inspect additions and removals. |
| `GUI-15` | **One-Click Offline HTML Snapshot** | Export the Harmony Ring, variable instruments, Wall Compass, and topology SVG as a single self-contained `.html` report shareable with anyone (no SEPAS install required). |
| `GUI-16` | **Non-Overlapping Topology Diagrams** | Dynamic spacious circle (`n ≤ 8`) or multi-column grid (`n > 8`) layout with truncated labels, `<title>` tooltips, soft edges, and legend. |

---

## The 19-Glyph Alphabet

| Concept | Unicode | ASCII | Role |
|---|:---:|:---:|---|
| Sep | `◎` | `@` / `SEP` | Real quantity with unit, frame, and mode |
| Positive Sway | `↗` | `~+>` | Continuous driving or amplifying influence |
| Negative Sway | `↘` | `~->` | Continuous draining or damping influence |
| Identity Pact | `≡` | `===` | Exact simultaneous algebraic law |
| Bidirectional Pact | `⇄` | `<=>` | Two-way exchange or balance law |
| Pass | `⫶` | `\|\|\|` | Smooth continuous operating regime transition |
| Wall | `⊘` | `!!` | Hard physical or safety invariant |
| Stasis | `✦` | `**` | Equilibrium target or optimization goal |
| Observe | `◉` | `(?)` | Derived telemetry, `GRADIENT OF`, `FLUX ACROSS` |
| Feedback | `⟳` | `<~>` | Closed-loop regulation toward a setpoint |
| Envelope | `⬡` | `<<>>` | Two-sided safety operating band |
| Field | `◫` | `##` | 1D/2D spatial continuum or compartment |
| Rhythm | `∿` | `~~` | Periodic forcing or slow drift |
| Echo | `⤺` | `<<~` | Transport delay or incubation lag |
| Uncertainty | `±` | `+/-` | Measurement error or correlated veil |
| Bridge | `⇌` | `<>` | Cross-realm coupling boundary |
| Spectrum | `◇` | `*?*` | Declarative parameter sweep axis (`EXPLORE`) |
| Pulse-Step | `⇢` | `-->` | Sweep range increment operator |
| Assimilation | `≋` | `~~=` | Live CSV data stream fusion (`ASSIMILATE`) |

---

## Domains Where SEPAS Excels

SEPAS is built for **any domain governed by simultaneous equations, units, uncertainty, and hard safety limits** — where a single silent unit bug or unverified assumption can cost lives, hardware, or scientific validity:

| Domain | Included Stdlib | Why SEPAS Beats Conventional Code Here |
|---|---|---|
| **Aerospace, Propulsion & ISRU** | `std/astro.sepas`, `std/avionics.sepas`, `std/propulsion.sepas`, `std/habitat.sepas` | Prevents coordinate-frame mixups, enforces thermal/pressure Walls natively, and emits SHA-256 Receipts for mission review (`01_lunar_greenhouse`, `03_martian_sabatier_isru`). |
| **Energy, Power Grids & Geothermal** | `std/grid.sepas`, `std/thermo.sepas`, `std/geothermal.sepas` | Simultaneous power/voltage/frequency balancing with hard Envelopes (`⬡`), Pareto trade-offs, and live What-If load sliders. |
| **Biomedical, Pharma & Radiology** | `std/pharma.sepas`, `std/radiology.sepas`, `std/bio.sepas`, `std/cellular.sepas`, `std/neuro.sepas` | Built-in concentration/dose dimensional safety, Michaelis-Menten equilibria, uncertainty propagation into patient-safety Walls, and SBML export. |
| **Climate, Ocean & Food Cold-Chain** | `std/climate.sepas`, `std/ocean.sepas`, `std/food.sepas` | Affine temperature safety (`°C`/`K`/`°F`), periodic Rhythm forcing (`∿`), transport Echo lags (`⤺`), and live CSV sensor assimilation (`≋`). |
| **Robotics, Structures & Materials** | `std/robotics.sepas`, `std/structures.sepas`, `std/materials.sepas` | Frame-transform verification, stress/strain Walls, multi-parameter Spectrum sweeps, and C99 export for embedded targets. |
| **Chemical Process & Education** | `examples/lessons/` (20 micro lessons) | Automatic stoichiometry checking, zero-install teaching workbench with Startup Guide, 19-glyph cheat sheet, and shareable offline HTML snapshots. |

---

## Comparisons With Existing Languages

### Language & Architecture Matrix

| Capability | **SEPAS v2.0** | **Python + SciPy** | **Rust** | **Blood** | **Julia** | **Modelica** | **MATLAB / Simulink** | **C / C++** |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Primary Paradigm** | Pure Declarative Equilibrium | Imperative / Multi | Systems / Ownership | Effect-Typed Systems | Scientific Imperative | Equation-Based DAE | Imperative + Block GUI | Low-Level Imperative |
| **Zero Imperative Bugs** (`for`/`if`/state) | **Yes (enforced)** | No | Partial | Partial | No | Partial | No | No |
| **Built-In SI Units + Affine `°C`/`K`/`°F`** | **Native (Compile-Time)** | Library (`pint`) | Crate (`uom`) | No | Package (`Unitful`) | Partial | Toolbox | Manual |
| **Coordinate-Frame Safety** | **Native** | Manual | Manual | No | Manual | Partial | Toolbox | Manual |
| **Stoichiometry Checker** | **Native** | No | No | No | No | No | No | No |
| **Hard Safety Walls (`⊘`) as First-Class Syntax** | **Yes** | Manual | No | Effects (logic) | Package (`JuMP`) | Assert only | Toolbox | Manual |
| **Built-In Uncertainty Propagation (`±`)** | **Native** | Library | Manual | No | Package | Rare | Toolbox | Manual |
| **Dual-Mode Debug (Source + Binary)** | **Yes + Auto-Heal** | Source only | Breakpoint/DWARF | Source | Source | Solver log | Visual break | GDB/LLDB |
| **Interactive Pictographical Outputs** | **Native Observatory** | Matplotlib/manual | External | No | Plots.jl | Plotter | Simulink Scope | External |
| **Sealed Deterministic Bytecode (`.sepc`)** | **SHA-256 Sealed** | `.pyc` (mutable) | Native binary | Native binary | Precompile cache | FMU | P-code / `.slx` | Native binary |
| **Cryptographic Experiment Receipts** | **Built-In** | External | External | No | External | No | No | External |
| **External Runtime Dependencies** | **0 (stdlib only)** | Heavy (`pip`) | Cargo crates | Toolchain | Julia + pkgs | Compiler stack | Commercial license | Build toolchain |

### Developer & Scientist Experience Comparison

| Task | Typical Workflow Elsewhere | SEPAS v2.0 Workflow |
|---|---|---|
| **Adding `meters + seconds` by mistake** | Silently produces nonsense floats or crashes late in production | Caught statically at compile time with exact line highlight (`SEP205`) |
| **Finding why a constraint failed** | Print 50 variables, add breakpoints, guess which parameter moved | Run `sepas-debug` on `.sepas` **or** `.sepc` → ranked causal blame + Auto-Heal repair |
| **Testing "What if ambient temp drops 4 °C?"** | Edit code, re-run script, compare terminal logs | Drag the live **Harmonic Dial slider** → instant ripple delta table & Wall margins |
| **Converting output `°C` ↔ `K` ↔ `°F`** | Edit formula or Google the conversion | Click the **Unit Converter Pill** directly on the Observatory card |
| **Sharing results with a non-coder** | Screenshots or ask them to install Python/conda | Click **Export HTML Report** → one offline `.html` file with dials, Wall Compass & SVG |
| **Proving a calculation wasn't tampered with** | Trust a PDF or notebook screenshot | `./bin/sepas verify-receipt run.receipt.json` |

---

## Security Architecture

SEPAS v2.0 is hardened across the bytecode loader, VM runtime, local HTTP workbench, and browser DOM:

| Layer | Protection | Implementation |
|---|---|---|
| **Bytecode Integrity** | SHA-256 tamper rejection & zip-bomb guard | `CompiledModule.from_bytes()` enforces 8 MB compressed / 32 MB decompressed limits via `zlib.decompressobj()` (`bytecode.sepk`). |
| **VM Execution Safety** | Stack overflow & OOB prevention | `execute_chunk()` enforces `_MAX_VM_STACK_DEPTH = 256` and bounds checks on `PUSH_CONST` / `LOAD_SEP` (`vm.sepk`). |
| **No Arbitrary Code Execution** | Zero `eval`/`exec` of user Realm logic | Declarative Realms compile strictly to bounded stack-VM opcodes — no shell, network, or filesystem ops inside `.sepas` code. |
| **Localhost CSRF & Size Limits** | Origin/Host validation & 2 MB body cap | `do_POST()` validates `Origin` against `127.0.0.1` / `localhost` / `Host` and rejects oversized or malformed JSON (`app.sepk`). |
| **Path Traversal Protection** | Safe-root allowlist on `/api/load` | Only `.sepas` files inside verified workspace/examples directories can be read; rejects null bytes & arbitrary paths (`app.sepk`). |
| **Safe Downloads** | `Content-Disposition` filename sanitization | Strips path components and illegal header characters on `.sepas` and `.sepc` downloads (`app.sepk`). |
| **Hardened Browser Headers** | Defense-in-depth HTTP headers | `Content-Security-Policy`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`, and `Permissions-Policy`. |
| **XSS Prevention** | Strict HTML escaping | Every dynamic value, diagnostic, wall label, hex preview, and disassembly string passes through `escHtml()` (`template.sepk`). |
| **Builder Sanitization** | Identifier scrubbing | `build_realm_source()` strips newlines and invalid characters from Realm names and domains (`builder.sepk`). |

---

## CLI Reference

```text
bin/sepas          check | settle | run | compile | strain | prove | explain | fmt |
                   export | verify-receipt | test | repl | studio | init | explore |
                   sensitivity | fuzz | coverage | bundle-desktop
bin/sepasc         Compile .sepas -> .sepc (--out, --disasm, --run)
bin/sepas-vm       Run .sepc (--json, --probes, --spectrum, --scenario, --vitals)
bin/sepas-debug    Dual-mode Resonance Tracer (--diff, --what-if, --auto-heal,
                   --worst-case, --interactive, --json)
bin/sepas-gui      Localhost Workbench (--port, --no-browser, --self-test)
bin/sepas-boot     Zero-dependency kernel loader, .sept test runner & `meta` (.sepm <-> .sepc0)
native/arm64_hex_vm/sepas-core-arm64
                   176-instruction raw ARM64 Mach-O VM (reads .sepc0 via stdin; Darwin/arm64)
```

---

## Standard Library Constellation (`std/`)

| Domain | Library | Domain | Library |
|---|---|---|---|
| Aerospace Life Support | `std/astro.sepas` | Geothermal | `std/geothermal.sepas` |
| Avionics | `std/avionics.sepas` | Electrical Grid | `std/grid.sepas` |
| Synthetic Biology | `std/bio.sepas` | Integrated Habitat | `std/habitat.sepas` |
| Cellular Regulation | `std/cellular.sepas` | Materials Science | `std/materials.sepas` |
| Climate | `std/climate.sepas` | Neuroscience | `std/neuro.sepas` |
| Marine Engineering | `std/ocean.sepas` | Pharmacology | `std/pharma.sepas` |
| Food Cold-Chain | `std/food.sepas` | Propulsion | `std/propulsion.sepas` |
| Radiology | `std/radiology.sepas` | Robotics | `std/robotics.sepas` |
| Structures | `std/structures.sepas` | Thermodynamics | `std/thermo.sepas` |

---

## Repository Layout

```text
sepas-lang/
├── bin/                   Extensionless launchers (sepas, sepasc, sepas-vm, sepas-debug, sepas-gui, sepas-boot)
├── native/arm64_hex_vm/   Raw 176-instruction ARM64 Mach-O VM (`sepas-core-arm64`) + hex/octal audit table
├── meta/                  SEPAS-Meta v0.1 programs (`.sepm`) and compiled `.sepc0` binaries
├── src/sepas/
│   ├── core/              Equilibrator Core N0–N10 (algebra, symbolic, relax, basins, fields, warmstart, trajectory, veils, vitals)
│   ├── lexer/ parser/     19-glyph tokenizer, lossless CST, AST nodes
│   ├── units/ analyzer/   SI units (yocto–yotta), frame transforms, stoichiometry, visibility
│   ├── formatter/ ir/     Bijective Unicode/ASCII formatter, PhenomenonGraph IR
│   ├── compiler/          Crystalizer codegen, hardened .sepc bytecode, bounded VM, dual-mode Resonance Tracer
│   ├── gui/               10-module localhost Workbench (Harmonic Observatory, 14 SVG charts, 6 themes, CSP, diffs)
│   ├── verifier/          Wall prover, Strain reports, Experiment Receipts
│   ├── academy/           10-step tour, 42-item tutor bank, lessons index
│   ├── testing/           Verification Fortress (dataforge, forge, fixtures, ledger)
│   ├── cli/ lsp/          CLI, REPL, JSON-RPC 2.0 LSP server
│   └── exporters/ studio/ Non-overlapping SVG, DOT, SBML, SPICE, C99, Python & JSON exporters
├── std/                   18 verified domain libraries (.sepas)
├── examples/              8 v1.0 flagships + atlas/ (09–18) + lessons/ (20 micro lessons) + data/
├── spec/                  SEPAS_SPEC.md, grammar.ebnf, UNITS_AND_FRAMES.md, SEMANTICS.md
├── docs/                  Scientist Guide, Cookbook, Quick Ref, Glossary, Troubleshooting, Migration, Architecture, Changelog
├── tooling/vscode/        TextMate grammar & 19-glyph snippets
├── benchmarks/            Performance & regression harness
└── tests/                 104 automated tests across Core, Fortress, Dual-Mode Debug, GUI v2, Atlas, Academy, LSP & ARM64 VM (.sept)
```

---

## Documentation

- [Scientist Guide](docs/SCIENTIST_GUIDE.md) · [Cookbook](docs/COOKBOOK.md) · [Quick Reference](docs/QUICK_REFERENCE.md)
- [Glossary](docs/GLOSSARY.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Lesson Plan](docs/LESSON_PLAN.md)
- [Architecture](docs/ARCHITECTURE.md) · [Migration Guide (v1 → v2)](docs/MIGRATION_GUIDE.md) · [Changelog](docs/CHANGELOG.md)
- [Formal Language Specification](spec/SEPAS_SPEC.md) · [EBNF Grammar](spec/grammar.ebnf) · [Units & Frames](spec/UNITS_AND_FRAMES.md) · [SEPAS-Meta Spec](spec/SEPAS_META_SPEC.md)

---

## Verification & Quality Seals

Every release enforces:
- **`104 / 104` tests passing** under `./bin/sepas-boot test`
- **`SELF-TEST OK`** under `./bin/sepas-gui --self-test` (`14 SVG charts, all routes verified`)
- **Raw ARM64 Mach-O VM audit:** 176 hex/octal instructions match `__text` bit-for-bit, **zero `bl`/`blr` calls**, and execute natively on Apple Silicon macOS
- **Zero JS syntax errors** (`node --check`) and live end-to-end assertions for Observatory dials, unit conversions, diagnostic line numbers, and What-If ripples
- **Zero third-party runtime imports** (verified by AST import audit)
- **Strict allowlisted file extensions** (`.sepas`, `.sepc`, `.sepc0`, `.sepm`, `.sepk`, `.sept`, `.hex`, plus extensionless launchers & `native/arm64_hex_vm/sepas-core-arm64`)
- **Zero stub markers** across the entire repository
- **Byte-identical v1.0 `.sepc` SHA-256 vault** and tamper-evident Experiment Receipts

---

## Contributing & License

Contributions, new domain libraries under `std/`, and example Realms are welcome. Please run `./bin/sepas-boot test` and `./bin/sepas-gui --self-test` before opening a pull request.

Dual-licensed under the terms in [LICENSE](LICENSE).
