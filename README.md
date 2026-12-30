<div align="center">

# SEPAS

**Self-Equilibrating Phenomenon Articulation System**

*A declarative, reality-first programming language for scientists and engineers — zero loops, zero branches, zero imperative assignments, zero external dependencies.*

[![Version](https://img.shields.io/badge/version-2.0.0%20Spectrum-0e7490?style=flat-square)](docs/CHANGELOG.md)
[![Runtime](https://img.shields.io/badge/runtime-zero%20dependencies-0f766e?style=flat-square)](#quick-start)
[![Glyphs](https://img.shields.io/badge/glyphs-19%20bijective-0284c7?style=flat-square)](#the-19-glyph-alphabet)
[![License](https://img.shields.io/badge/license-Apache--2.0%20%2F%20MIT-475569?style=flat-square)](LICENSE)

[Quick Start](#quick-start) · [Language Overview](#a-first-realm) · [Compiler & VM](#architecture) · [Dual-Mode Debugger](#dual-mode-resonance-tracer) · [GUI Workbench](#native-gui-workbench) · [Specification](spec/SEPAS_SPEC.md) · [Docs](docs/SCIENTIST_GUIDE.md)

</div>

---

SEPAS (`2.0.0 "Spectrum"`) is an original, first-party scientific programming language where physical and biological systems are articulated as simultaneous **Realms** of quantities (**Seps**), laws (**Pacts**), continuous influences (**Sways**), hard invariants (**Walls**), and equilibrium goals (**Stasis**).

Instead of writing step-by-step control flow, you state what must hold true — with SI dimensional algebra, coordinate-frame safety, and stoichiometry checked statically. The **Crystalizer** compiles verified `.sepas` Realms into SHA-256-sealed `.sepc` bytecode **Harmonic Seals** executed directly on the standalone `sepas-vm` and Equilibrator Core.

## Highlights

- **Pure Declarative Paradigm** — Imperative constructs (`for`, `while`, `if`, `def`, `class`, `=`, `{}`, `;`, `[]`) are statically rejected with Scientist-First Diagnostics suggesting the declarative equivalent.
- **19 Bijective Unicode / ASCII Glyphs** — Every Unicode symbol has an exact ASCII alias that parses to the identical AST and round-trips losslessly through `./bin/sepas fmt`.
- **Novel Dual-Mode Resonance Tracer (`sepas-debug`)** — Debug interactively from **either raw `.sepas` source** (line/column blame + paste-ready `.sepas` repair snippets) **or compiled `.sepc` Harmonic Seals** (zero source required, `@slot`/`@chunk` attribution).
- **10-Module Localhost GUI Workbench (`sepas-gui`)** — Zero-CDN, inline-SVG workbench with 14 deterministic charts, Crystal Light / Abyss Dark themes, Command Palette (`Ctrl+K` / `Cmd+K`), 7-step Guided Realm Builder, drag-and-drop `.sepc` inspector, Session Journal, and embedded REPL.
- **Equilibrator Core (N0–N10)** — First-party Augmented-Lagrangian + projected L-BFGS solver, multi-start basin certificates, sparse 1D/2D field assembly, Dormand-Prince trajectory integration, scrambled LHS/MC correlated uncertainty propagation, warm-start cache, and deterministic SHA-256 Vitals digests.
- **Cryptographic Reproducibility** — Byte-identical `.sepc` Harmonic Seals across rebuilds and offline-verifiable Experiment Receipts (`./bin/sepas verify-receipt`).
- **18-Domain Standard Library (`std/`)** — Verified physical, biological, aerospace, clinical, energy, marine, and structural Realms with `PUBLIC`/`PRIVATE` visibility and `DRAW FROM ... AS` aliasing.

## Quick Start

No package manager or build step is required. Run straight from a clean checkout:

```sh
# 1. Verify installation & run the full test suite
./bin/sepas-boot test

# 2. Check a flagship Realm (syntax, SI units, frames, stoichiometry)
./bin/sepas check examples/01_lunar_greenhouse.sepas

# 3. Settle equilibrium and record a cryptographic Experiment Receipt
./bin/sepas settle examples/01_lunar_greenhouse.sepas --receipt dome.receipt.json
./bin/sepas verify-receipt dome.receipt.json

# 4. Crystalize (.sepas -> .sepc) and run on the native bytecode VM
./bin/sepasc examples/03_martian_sabatier_isru.sepas -o sabatier.sepc --disasm
./bin/sepas-vm sabatier.sepc --probes

# 5. Dual-mode Resonance Tracer (raw source OR compiled .sepc)
./bin/sepas-debug examples/08_strain_conflict_demo.sepas
./bin/sepasc examples/08_strain_conflict_demo.sepas -o conflict.sepc
./bin/sepas-debug conflict.sepc --auto-heal
./bin/sepas-debug --interactive conflict.sepc

# 6. Launch the Native GUI Workbench (or run headless self-test)
./bin/sepas-gui
./bin/sepas-gui --self-test
```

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

## Architecture

```text
  Realm (.sepas)
       │
       ▼
  Lexer (19 bijective glyphs · SEP001–SEP006 imperative rejection)
       │
       ▼
  Parser (Lossless CST + AST · single-pass recovery)
       │
       ▼
  Semantic Analyzer (SI Units yocto–yotta · Frame transforms · Stoichiometry)
       │
       ▼
  PGIR (PhenomenonGraph) ──────► Exporters (SVG, DOT, SBML, SPICE, JSON)
       │
       ▼
  Crystalizer (`sepasc`) ──────► Harmonic Seal (.sepc: SEPC + SHA-256 + zlib pulses)
       │
       ├──► Native VM (`sepas-vm`) + Equilibrator Core (`src/sepas/core/*.sepk`)
       │        ├── Spectrum (`--spectrum`) · Scenarios (`--scenario`)
       │        ├── Trajectory Ribbon · 1D/2D Field · Uncertainty Veil
       │        └── Sensitivity Prism · Pareto Cascade · Vitals Digest
       │
       ├──► Dual-Mode Resonance Tracer (`sepas-debug`)
       │        ├── Raw `.sepas` mode (line/col blame + applied repair)
       │        └── Compiled `.sepc` mode (zero-source `@slot` debugging)
       │
       └──► Native GUI Workbench (`sepas-gui`, 10 `.sepk` modules, 14 SVG charts)
```

## Dual-Mode Resonance Tracer

`sepas-debug` replaces line-by-line stepping with causal sensitivity debugging across both representations:

| Capability | Command / API |
|---|---|
| Raw `.sepas` causal blame + source excerpt | `./bin/sepas-debug realm.sepas` |
| Compiled `.sepc` zero-source blame | `./bin/sepas-debug realm.sepc` |
| Multi-Sep Auto-Heal (1/2/3-Sep minimal plans) | `./bin/sepas-debug realm.sepc --auto-heal` |
| Seal Diff (bytes, pulses, equilibria, margins) | `./bin/sepas-debug --diff old.sepc new.sepc` |
| Deterministic Worst-Case Search | `./bin/sepas-debug realm.sepc --worst-case` |
| Counterfactual What-If Ripple | `./bin/sepas-debug realm.sepc --what-if SEP VALUE` |
| Interactive Dual-Mode Shell | `./bin/sepas-debug --interactive realm.sepas\|realm.sepc` |
| Tornado Trace, Causal Bloom, Gradient Rose, Pulse Record | `ResonanceDebugger` API & GUI Workbench |

## Native GUI Workbench

Launch `./bin/sepas-gui` for a local-only, zero-CDN scientific workbench featuring:

- **14 Deterministic Inline SVG Charts** (`equilibrium_hbar`, `wall_margin_gauge`, `trajectory_ribbon`, `field_heatmap`, `pareto_curve`, `pulse_frequency`, `convergence_trace`, `whatif_matrix`, `spectrum_curve`, `confidence_veil`, `scenario_matrix`, `assimilation_decay`, `realm_topology`, `seal_diff_chart`)
- **19-Glyph Palette**, live diagnostics pill, formatter toggle, and editor completions
- **Harmonic Seal Dropzone** — drop any `.sepc` file to inspect pulses, diffs, and causal blame without source
- **7-Step Guided Realm Builder**, **Session Journal & Lab Reports**, **Embedded REPL**, **Command Palette (`Ctrl+K` / `Cmd+K`)**, **Crystal Light / Abyss Dark themes**, and strict CSP headers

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

## CLI Reference

```text
bin/sepas          check | settle | strain | prove | explain | fmt | export |
                   verify-receipt | test | repl | studio | init | explore |
                   sensitivity | fuzz | coverage | bundle-desktop
bin/sepasc         Compile .sepas -> .sepc (--out, --disasm, --run)
bin/sepas-vm       Run .sepc (--json, --probes, --spectrum, --scenario, --vitals)
bin/sepas-debug    Dual-mode Resonance Tracer (--diff, --what-if, --auto-heal,
                   --worst-case, --interactive, --json)
bin/sepas-gui      Localhost Workbench (--port, --no-browser, --self-test)
bin/sepas-boot     Zero-dependency kernel loader & .sept test runner
```

## Repository Layout

```text
sepas-lang/
├── bin/                   Extensionless launchers (sepas, sepasc, sepas-vm, sepas-debug, sepas-gui, sepas-boot)
├── src/sepas/
│   ├── core/              Equilibrator Core N0–N10 (algebra, symbolic, relax, basins, fields, warmstart, trajectory, veils, vitals)
│   ├── lexer/ parser/     19-glyph tokenizer, lossless CST, AST nodes
│   ├── units/ analyzer/   SI units (yocto–yotta), frame transforms, stoichiometry, visibility
│   ├── formatter/ ir/     Bijective Unicode/ASCII formatter, PhenomenonGraph IR
│   ├── compiler/          Crystalizer codegen, .sepc bytecode, VM, dual-mode Resonance Tracer
│   ├── gui/               10-module localhost Workbench (14 SVG charts, CSP, themes)
│   ├── verifier/          Wall prover, Strain reports, Experiment Receipts
│   ├── academy/           10-step tour, 42-item tutor bank, lessons index
│   ├── testing/           Verification Fortress (dataforge, forge, fixtures, ledger)
│   ├── cli/ lsp/          CLI, REPL, JSON-RPC 2.0 LSP server
│   └── exporters/ studio/ Artifact generators & legacy visual studio
├── std/                   18 verified domain libraries (.sepas)
├── examples/              8 v1.0 flagships + atlas/ (09–18) + lessons/ (20 micro lessons) + data/
├── spec/                  SEPAS_SPEC.md, grammar.ebnf, UNITS_AND_FRAMES.md, SEMANTICS.md
├── docs/                  Scientist Guide, Cookbook, Quick Ref, Glossary, Troubleshooting, Migration, Architecture, Changelog
├── tooling/vscode/        TextMate grammar & 19-glyph snippets
├── benchmarks/            Performance & regression harness
└── tests/                 Legacy, Core, Fortress, Dual-Mode Debug, GUI v2, Atlas, Academy & LSP suites (.sept)
```

## Documentation

- [Scientist Guide](docs/SCIENTIST_GUIDE.md) · [Cookbook](docs/COOKBOOK.md) · [Quick Reference](docs/QUICK_REFERENCE.md)
- [Glossary](docs/GLOSSARY.md) · [Troubleshooting](docs/TROUBLESHOOTING.md) · [Lesson Plan](docs/LESSON_PLAN.md)
- [Architecture](docs/ARCHITECTURE.md) · [Migration Guide (v1 → v2)](docs/MIGRATION_GUIDE.md) · [Changelog](docs/CHANGELOG.md)
- [Formal Language Specification](spec/SEPAS_SPEC.md) · [EBNF Grammar](spec/grammar.ebnf) · [Units & Frames](spec/UNITS_AND_FRAMES.md)

## Verification & Quality Seals

Every release enforces:
- **100% pass rate** under `./bin/sepas-boot test` and `./bin/sepas-gui --self-test`
- **Zero third-party runtime imports** (verified by AST import audit)
- **Pure SEPAS file extensions** (`.sepas`, `.sepc`, `.sepk`, `.sept`, extensionless launchers)
- **Zero stub markers** and **pure SEPAS terminology** across active user surfaces
- **Byte-identical v1.0 `.sepc` SHA-256 vault** and tamper-evident Experiment Receipts

## License

Dual-licensed under the terms in [LICENSE](LICENSE).
