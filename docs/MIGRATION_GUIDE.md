# SEPAS v2.0 Migration Guide (v1.0 → v2.0)

SEPAS v2.0 ("Spectrum") is **100% backward compatible** with v1.0 Realms,
glyphs, Harmonic Seals (`.sepc`), Experiment Receipts, and CLI commands.

## What Is New (Strictly Additive)
- **Three new bijective glyphs:** `◇` (`*?*`, Spectrum), `⇢` (`-->`, Pulse-Step),
  and `≋` (`~~=`, Assimilation).
- **Fixed `##` (`◫`) formatter round-trip:** all 19 glyphs convert losslessly
  between Unicode and ASCII via `./bin/sepas fmt`.
- **New sections:** `EXPLORE`, `SCENARIOS`, `ASSIMILATE`, `SENSITIVITY`,
  `SETTLE`, and `PARETO frontier on N points` inside `STASIS`.
- **Dual-mode debugging:** `./bin/sepas-debug` now accepts BOTH raw `.sepas`
  files and compiled `.sepc` seals, plus `--diff`, `--auto-heal`, `--worst-case`,
  and `--interactive`.
- **Byte-identical v1.0 `.sepc` seals:** Empty v2.0 fields are omitted during
  serialization so all 8 v1.0 flagship SHA-256 digests stay unchanged.
