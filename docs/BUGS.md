<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 John Knipper -->

# Upstream Box64 defects fixed in this queue

Every defect in upstream Box64 code that we find and fix is listed here. The
fix lives in our patch queue and never waits on upstream. Box64 does not
accept pull requests that are fully or predominantly AI-generated
(CONTRIBUTING.md and AGENTS.md at upstream main 22f67f2, checked 2026-11-01),
so we open no pull request there. When the lock moves to a newer upstream,
check each entry: drop our patch if upstream fixed the defect.

| ID | Defect | Fixed by | Present upstream |
|---|---|---|---|
| B64-1 | 64-bit bit operations truncated on LLP64 builds | [0001](../patches/0001-emu-64-bit-builtins-and-shifts-for-llp64.patch) | yes, main 22f67f2 (2026-11-01) |
| B64-2 | The WOW64 interpreter discards the Windows thread's FS base | [0002](../patches/0002-emu-preserve-wow64-thread-fs-base.patch) | observed at pinned e86a766 |
| B64-3 | An external build directory stamps an unrelated Git revision into the DLL | [0003](../patches/0003-build-identify-the-source-revision.patch) | observed at pinned e86a766 |

## B64-1: 64-bit bit operations truncated on LLP64 builds

On an LLP64 build (Windows ARM64EC `box64ec.dll`), `long` is 32 bits. The
interpreter uses `long`-width builtins and constants for 64-bit operands:

| File | Line | Code | Effect |
|---|---|---|---|
| src/emu/x64runf30f.c | 462 | `__builtin_popcountl(ED->q[0])` | `POPCNT r64` counts only the low 32 bits |
| src/emu/x64runf30f.c | 519 | `__builtin_clzl(tmp64u)` | `LZCNT r64` wrong |
| src/emu/x64run66f30f.c | 64, 121 | same two calls | same, with the 66 prefix |
| src/emu/x64primop.c | 883 | `(1L << cnt) - 1` in `rol64` | undefined for counts 32 to 63 |
| src/emu/x64primop.c | 974 | `(1L << (64 - cnt)) - 1L` in `ror64` | undefined for counts 1 to 32 |
| src/emu/x64runavxf20f3a.c | 68 | `(1L << (64 - u8)) - 1L` in `RORX r64` | same |

On LP64 Linux builds `long` is 64 bits, so these lines are correct there.

Reproduction under the ARM64EC interpreter: `popcnt rax, [0xF0F0F0F0F0F0F0F1]`
returns 17 instead of 33; `lzcnt` of `0x0000100000000000` is wrong; `rol rax,
40` of `0x0123456789abcdef` does not give `0xabcdef0123456789`. Found by the
wincompat-aros W-CPU workload (`tests/w-con/cpu.h`).

Fix: `__builtin_popcountll`, `__builtin_clzll` and `1ULL` at the seven sites.

## B64-2 — WOW64 interpreter loses the thread's FS base

The Windows CPU entry records the current 32-bit thread's environment block
in the emulator. During an FS override the interpreter called the Linux
selector lookup. Its Windows implementation returned NULL. On both ARM64
Linux and installed AROS the process logged repeated GetSegmentBase errors
before the user32 loader test completed. Preserving the FS base gives the
same i386 program a successful LoadLibrary, normal output and exit zero
on both hosts with BOX64_DYNAREC=0. Three M1 launches also drained the
native workers, sockets and synchronization contexts.

## B64-3 — Incorrect source revision in an out-of-tree build

CMake ran git rev-parse in the build directory. When that directory belonged
to another checkout the DLL banner identified the enclosing project. Running
both header-generation recipes in the Box64 source directory gives the
expected revision when building out of tree.
