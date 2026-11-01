<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 John Knipper -->

# 64-bit bit operations truncated on LLP64 builds

For John. Box64's contribution rules (CONTRIBUTING.md, AGENTS.md) refuse
pull requests written by an AI and ask agents not to submit on a
contributor's behalf, so nothing was filed upstream. These are the facts for
a human report or fix.

## Defect

On an LLP64 build (Windows ARM64EC `box64ec.dll`), `long` is 32 bits. The
interpreter uses `long`-width builtins and constants for 64-bit operands:

| File (upstream main 22f67f2, 2026-11-01) | Line | Code | Effect |
|---|---|---|---|
| src/emu/x64runf30f.c | 462 | `__builtin_popcountl(ED->q[0])` | `POPCNT r64` counts only the low 32 bits |
| src/emu/x64runf30f.c | 519 | `__builtin_clzl(tmp64u)` | `LZCNT r64` wrong |
| src/emu/x64run66f30f.c | 64, 121 | same two calls | same, with the 66 prefix |
| src/emu/x64primop.c | 883 | `(1L << cnt) - 1` in `rol64` | undefined for counts 32 to 63 |
| src/emu/x64primop.c | 974 | `(1L << (64 - cnt)) - 1L` in `ror64` | undefined for counts 1 to 32 |
| src/emu/x64runavxf20f3a.c | 68 | `(1L << (64 - u8)) - 1L` in `RORX r64` | same |

On LP64 Linux builds `long` is 64 bits, so these lines are correct there.

## Reproduction

Under the ARM64EC interpreter, `popcnt rax, [0xF0F0F0F0F0F0F0F1]` returns 17
instead of 33; `lzcnt` of `0x0000100000000000` is wrong; `rol rax, 40` of
`0x0123456789abcdef` does not give `0xabcdef0123456789`.

## Fix

`__builtin_popcountll`, `__builtin_clzll` and `1ULL` at the seven sites:
[patches/0001](../patches/0001-emu-64-bit-builtins-and-shifts-for-llp64.patch).
Upstream also asks for a passing `ctest` on the relevant build.
