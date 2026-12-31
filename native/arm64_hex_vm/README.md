# SEPAS Core Raw ARM64 Machine-Code VM (`sepas-core-arm64`)

A **real, minimal, zero-runtime-dependency macOS ARM64 (`Darwin/arm64`) Mach-O executable** built from **176 documented raw hexadecimal/octal ARM64 machine-code instructions (704 bytes)**.

- **Zero Python** at runtime
- **Zero C compiler** and **zero assembler**
- **Zero `bl` / `blr` calls** (verified with Apple `objdump -d`) — uses **100% direct Darwin `svc #0x80` syscalls** (`SYS_read`, `SYS_write`, `SYS_exit`)
- **Note on Apple Silicon signing:** macOS requires an ad-hoc code signature (`codesign -s -`) for newly emitted `arm64` Mach-O executables, and `dyld` requires declaring `/usr/lib/libSystem.B.dylib` in the load command table even though our `__text` section **never calls a single function inside it**.

## Files
- `sepas_core_arm64.hex` — Complete 176-instruction table with offset (hex), 32-bit word (hex), 32-bit word (octal), and ARM64 mnemonic comment.
- `sepas-core-arm64` — Signed `Darwin/arm64` Mach-O executable whose `__text` section matches `sepas_core_arm64.hex` byte-for-byte.

## Try It on Apple Silicon (macOS ARM64)

```sh
# Safe thermal equilibrium: prints "32" and exits 0
./native/arm64_hex_vm/sepas-core-arm64 < meta/thermal_check.sepc0
echo "exit=$?"

# Wall violation (45 > 38): exits 42 directly from raw ARM64 code
./native/arm64_hex_vm/sepas-core-arm64 < meta/thermal_breach.sepc0
echo "exit=$?"

# Independently verify zero libc/function calls
objdump -d native/arm64_hex_vm/sepas-core-arm64 | grep -E '\bbl\b|\bblr\b' || echo "ZERO external calls"
```
