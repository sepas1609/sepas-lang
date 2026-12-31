# SEPAS-Meta v0.1 (`*.sepm`) — Minimal Self-Hosting Bootstrap Specification

**SEPAS-Meta** is the minimal procedural kernel language designed cleanly *outside* pure declarative `.sepas` Realms so that:
- **Pure `.sepas`** remains 100% declarative (zero loops, zero branches, zero mutable state, zero syscalls) for scientists and engineers.
- **`SEPAS-Meta` (`.sepm`)** provides the smallest possible Turing-complete bootstrap surface capable of compiling itself and executing on the raw machine-code **SEPAS Core VM (`sepas-core-arm64`)**.

---

## Architecture Honesty & Bootstrap Stages

| Stage | Status | Host / Runtime | What Runs Here |
|---|---|---|---|
| **Stage-0 (Current)** | **Live & Verified** | Python 3 stdlib (`.sepk` / `.sept`) + Web UI (`HTML/CSS/JS/SVG`) **plus** genuine raw ARM64 hex VM (`native/arm64_hex_vm/sepas-core-arm64`) | Full v2.0 workbench runs on Python 3 stdlib; minimal `.sepc0` bytecode executes **directly on Apple Silicon hardware** via 176 hand-encoded ARM64 instructions (zero Python, zero C, zero libc calls, zero Bash). |
| **Stage-1 (Next)** | Planned | `SEPAS-Meta` compiler emitting `.sepc0` + native CPU backends | Lexer, parser, and bytecode emitter written in `.sepm`, compiling directly to `.sepc0` and raw machine code. |
| **Stage-2 (Long-Term)** | Planned | Self-hosted `SEPAS-Meta` | Full `sepasc` and `sepas-vm` rebuilt inside `SEPAS-Meta`, retiring the Stage-0 Python host. |

> **Why this honesty matters:** Real-world languages always begin with a Stage-0 host (Rust bootstrapped in OCaml, Go in C, Python in C, TypeScript in JS). Naming `.sepk`/`.sept` explicitly as Stage-0 Python modules while building **Option B** (real raw ARM64 machine-code VM) and **Option D** (`SEPAS-Meta` self-hosting spec) keeps the repository 100% transparent and technically rigorous.

---

## The `.sepc0` Raw Binary Bytecode Format

Executed directly by `native/arm64_hex_vm/sepas-core-arm64` via `stdin`:

- **Magic header (5 bytes):** ASCII `SEPC0` (`53 45 50 43 30`)
- **Operand stack:** 256 × signed 64-bit integers (`i64`), hardware bounds-checked
- **Bytecode limit:** 4096 bytes per program

| Opcode (Hex) | Octal | Mnemonic | Payload | Semantics |
|:---:|:---:|---|---|---|
| `0x01` | `0o001` | `PUSH_I32` | 4-byte LE signed `i32` | Sign-extend to `i64` and push |
| `0x02` | `0o002` | `ADD` | none | Pop `b`, `a` → push `a + b` |
| `0x03` | `0o003` | `SUB` | none | Pop `b`, `a` → push `a - b` |
| `0x04` | `0o004` | `MUL` | none | Pop `b`, `a` → push `a * b` |
| `0x05` | `0o005` | `DIV` | none | Pop `b`, `a` → if `b == 0` exit `43`, else push `a / b` |
| `0x06` | `0o006` | `CLAMP_MIN` | none | Pop `lo`, `v` → push `max(v, lo)` |
| `0x07` | `0o007` | `CLAMP_MAX` | none | Pop `hi`, `v` → push `min(v, hi)` |
| `0x08` | `0o010` | `WALL_LE` | none | Pop `lim`, `v` → if `v > lim` exit **`42`** (Wall breached) |
| `0x09` | `0o011` | `PRINT_DEC` | none | Pop `v` → write signed decimal + `\n` via `SYS_write(1)` |
| `0xFF` | `0o377` | `HALT` | none | Exit `0` via `SYS_exit(0)` |

### Deterministic VM Exit Codes

| Exit Code | Meaning |
|:---:|---|
| `0` | Halted cleanly (`HALT` or end-of-stream); all Walls satisfied |
| `10` | Invalid header (missing `SEPC0` magic or `< 5` bytes) |
| `11` | Unknown opcode |
| `12` | VM operand stack underflow |
| `13` | VM operand stack overflow (`> 256` slots) |
| `14` | Truncated `PUSH_I32` immediate |
| `42` | Hard safety **Wall violated** (`WALL_LE`) |
| `43` | Division by zero (`DIV`) |

---

## `SEPAS-Meta` Core Primitives (`.sepm`)

Planned minimal grammar for Stage-1 self-hosting:

| Primitive | Role |
|---|---|
| `PUSH <i32>` | Emit `0x01 <i32>` |
| `ADD` / `SUB` / `MUL` / `DIV` | Emit arithmetic opcodes `0x02`–`0x05` |
| `CLAMP_MIN` / `CLAMP_MAX` | Emit band-clamping opcodes `0x06`–`0x07` |
| `WALL_LE` | Emit safety-invariant trap `0x08` |
| `PRINT_DEC` | Emit decimal stdout syscall `0x09` |
| `HALT` | Emit clean exit `0xFF` |
| `META <name>` / `END` | Declare a minimal bootstrap kernel unit |
| Stage-1 planned: `LET`, `BUF`, `LOOP`, `WHEN`, `READ`, `WRITE`, `EMIT`, `CALL` | Minimal procedural self-hosting primitives (isolated to `.sepm`, never allowed in pure `.sepas`) |

---

## Stage-0 CLI (`./bin/sepas-boot meta`)

The Stage-0 assembler/disassembler lives in `src/sepas/meta/__init__.sepk`:

```sh
# Assemble .sepm -> .sepc0 binary bytecode
./bin/sepas-boot meta assemble meta/thermal_check.sepm -o /tmp/thermal_check.sepc0

# Disassemble .sepc0 -> canonical .sepm source
./bin/sepas-boot meta disasm meta/thermal_check.sepc0

# Run .sepm or .sepc0 directly on the raw ARM64 Mach-O VM (Apple Silicon macOS)
./bin/sepas-boot meta run meta/thermal_check.sepm     # prints 32, exits 0
./bin/sepas-boot meta run meta/thermal_breach.sepm    # exits 42 (Wall violated)
```
