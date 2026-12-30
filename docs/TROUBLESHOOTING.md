# SEPAS v2.0 Troubleshooting

## Imperative Syntax Rejected (`SEP002`, `SEP003`, `SEP005`)
SEPAS forbids loops, branches, assignment, braces, brackets, and semicolons.
Replace `=` with `≡` (exact law) or `fixed`/`around` on a `◎` Sep, and replace
`if`/`else` with smooth `PASS` (`⫶`) regimes.

## Dimensional or Frame Mismatch (`SEP205`, `SEP207`, `SEP210`, `SEP211`)
Verify both sides share identical SI dimensions and compatible coordinate frames
(e.g., `scalar` is compatible with every frame; `body` and `world` require an
explicit conversion factor via `by <expr>`).

## Strained Realm / Wall Violation
Run the dual-mode Resonance Tracer on either raw source or a compiled seal:
```sh
./bin/sepas-debug my_realm.sepas --auto-heal
./bin/sepas-debug my_realm.sepc --auto-heal
```
Inspect the ranked causal blame scores and paste-ready `.sepas` repair snippet.
