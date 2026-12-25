<!-- SPDX-License-Identifier: MIT -->
<!-- Copyright (c) 2026 John Knipper -->

# Box64 for AROS

Downstream patch queue for the Box64EC translator used by Windows x64
programs on AArch64 AROS. Upstream Box64 is cloned separately and pinned in
[upstream.lock.json](upstream.lock.json); this repository holds only our
ordered changes in [patches/series](patches/series). Box64 is MIT licensed;
each patch keeps upstream's notices.

The program plan, acceptance and runtime evidence live in
[wincompat-aros](https://github.com/pomaros/wincompat-aros): see its roadmap
rows W-XLT and W-CPU and `docs/desktop/box64ec-patched-build-evidence.json`.

## Building

Apply the series with `git am --keep-cr` (upstream mixes CRLF and LF) on a
detached worktree of the pinned commit,
then build the ARM64EC DLL as described in wincompat-aros
`docs/desktop/BOX64EC-BUILD.md` (LLVM-MinGW 20261020, `-DNOBOX64=ON
-DARM64EC=ON -DARM64=ON -DARM_DYNAREC=OFF`). Record the replayed tree and the
DLL hash in the build evidence before using it in a runtime gate.

## Patches

| Patch | Change | Bug |
|---|---|---|
| 0001 | POPCNT/LZCNT with REX.W and 64-bit ROL/ROR/RORX used `long` builtins and `1L <<`, which are 32 bits under LLP64 (the Windows ARM64EC build). Uses `long long`/`1ULL`. Found by the W-CPU workload. | [B64-1](docs/BUGS.md#b64-1-64-bit-bit-operations-truncated-on-llp64-builds) |
| 0002 | Retain the Windows FS base for i386 Wine programs running with the interpreter. | [B64-2](docs/BUGS.md#b64-2--wow64-interpreter-loses-the-threads-fs-base) |
| 0003 | Record the Box64 source revision in out-of-tree builds. | [B64-3](docs/BUGS.md#b64-3--incorrect-source-revision-in-an-out-of-tree-build) |

Upstream defects we fix are listed in [docs/BUGS.md](docs/BUGS.md). Box64
refuses AI-generated pull requests, so nothing is submitted there.

## License

Documentation and tooling use [MIT](LICENSE). The patches change Box64, which is
MIT licensed as well, and keep its copyright notices.
