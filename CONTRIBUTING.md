# Contributing to SEPAS

Thank you for contributing to **SEPAS** (*Self-Equilibrating Phenomenon Articulation System*).

## Development Setup

SEPAS requires zero external packages and no build step. Clone the repository and run the suite directly:

```sh
./bin/sepas-boot test
./bin/sepas-gui --self-test
```

## Engineering Rules (The Ten Seals)

1. **Pure SEPAS extensions:** `.sepk` (kernel), `.sept` (tests), `.sepas` (Realms), `.sepc` (Harmonic Seals), and extensionless launchers under `bin/`.
2. **Zero third-party runtime imports:** standard-library only across `src/`, `tests/`, and `benchmarks/`.
3. **Zero stubs or placeholders:** every feature, button, and chart performs real computation.
4. **Pure declarative `.sepas` syntax:** no loops, branches, or assignments in Realm source files.
5. **Bijective Glyph Law:** every Unicode glyph must have an exact ASCII alias round-tripping through `./bin/sepas fmt`.
6. **Pure SEPAS terminology:** follow [docs/GLOSSARY.md](docs/GLOSSARY.md) across UI, CLI, docs, and diagnostics.
7. **Backward compatibility:** v1.0 Realms, `.sepc` SHA-256 digests, and Experiment Receipts must remain valid.
8. **Determinism:** identical source, data, tolerance profile, and seed produce identical outputs.

## Submitting a Pull Request

1. Ensure `./bin/sepas-boot test` and `./bin/sepas-gui --self-test` pass 100%.
2. Run `./bin/sepas check` on any added or modified `.sepas` Realms.
3. Update `spec/` and `docs/` alongside any language or tooling changes.
4. Keep commits focused and descriptive (e.g., `crystalizer: ...`, `tracer: ...`, `workbench: ...`).
