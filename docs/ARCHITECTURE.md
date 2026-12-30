# SEPAS v2.0 Architecture

```text
.sepas Realm
   │
   ▼
Lexer (`src/sepas/lexer/`) ── 19 bijective glyphs + SEP001–SEP006 rejection
   │
   ▼
Parser (`src/sepas/parser/`) ── Lossless CST + AST (single-pass recovery)
   │
   ▼
Analyzer + Units (`src/sepas/analyzer/`, `src/sepas/units/`)
   │  SI yocto–yotta · frame transforms · stoichiometry · PUBLIC/PRIVATE
   ▼
PGIR (`src/sepas/ir/`) ── PhenomenonGraph
   │
   ├──► Crystalizer (`src/sepas/compiler/codegen.sepk`, `bytecode.sepk`)
   │        └── Harmonic Seal (.sepc = SEPC + ver + SHA-256 + zlib JSON/pulses)
   │
   ├──► Native VM (`src/sepas/compiler/vm.sepk`)
   │        └── Equilibrator Core (`src/sepas/core/*.sepk`: N0–N10)
   │
   ├──► Dual-Mode Resonance Tracer (`src/sepas/compiler/debugger.sepk`)
   │        ├── Raw `.sepas` mode (line/col blame + applied repair)
   │        └── Compiled `.sepc` mode (zero-source `@slot` attribution)
   │
   └──► Native GUI Workbench (`src/sepas/gui/*.sepk`, 10 modules, 14 SVG charts)
```

All runtime modules stay strictly standard-library-only with pure SEPAS file
extensions (`.sepk`, `.sept`, `.sepas`, `.sepc`, and extensionless launchers).
