# SEPAS Changelog

## 2.0.0 — "Spectrum" (2026-12-30)

### Added
- **3 New Bijective Glyphs (19 total):** `◇`/`*?*` (Spectrum), `⇢`/`-->` (Pulse-Step), `≋`/`~~=` (Assimilation); fixed `##` (`◫`) formatter round-trip bug so all 19 glyphs are strictly bijective.
- **Language v2.0 Features:** `EXPLORE`, `SCENARIOS`, `ASSIMILATE`, `SENSITIVITY`, `PARETO`, `SETTLE`, `PUBLIC`/`PRIVATE` visibility, `DRAW FROM ... AS`, 2D `FIELD` grids, `GRADIENT OF`/`FLUX ACROSS`, correlated `±` uncertainty, and `PROBE` extensions (`USING scenario`, `EXPECT probability/trajectory/settles`).
- **Units & Frames:** Full SI prefixes (yocto–yotta), currencies, counts, radiology/food/propulsion units, and `transform_vector_frame` across `scalar`, `inertial`, `body`, `world`, `rotating`, and `orbital`.
- **Equilibrator Core N0–N10:** Split into 10 modular `.sepk` files (`algebra`, `symbolic`, `relax`, `basins`, `fields`, `warmstart`, `trajectory`, `veils`, `vitals`, `sepas_math`).
- **Dual-Mode Resonance Tracer (`sepas-debug`):** Interactive debugging from BOTH raw `.sepas` source and compiled `.sepc` seals, plus C1–C10 (1/2/3-Sep Auto-Heal, Seal Diff `--diff`, Tornado Trace, Causal Bloom, What-If Matrix, Worst-Case Search, Gradient Rose, Convergence Trace, repair export, Pulse Record export).
- **Modular 10-File `sepas-gui` Workbench:** 14 deterministic inline SVG charts, Crystal Light / Abyss Dark themes, Command Palette (`Ctrl+K`/`Cmd+K`), 7-step Guided Realm Builder, `.sepc` dropzone & diff, Session Journal & Lab Reports, embedded REPL, CSP headers, and `--self-test`.
- **Standard Library Constellation:** Expanded from 6 to 18 verified `.sepas` libraries (`pharma`, `geothermal`, `ocean`, `robotics`, `grid`, `food`, `avionics`, `radiology`, `cellular`, `propulsion`, `habitat`, `structures`).
- **Realm Atlas & Academy:** Added `examples/atlas/09..18_*.sepas`, 20 micro lessons (`examples/lessons/`), `src/sepas/academy/*`, updated docs, LSP (19 glyphs), VS Code grammar/snippets, and zero-dependency CI.
