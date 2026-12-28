---
id: ECO-0044
title: libc370 does not build with LIBC370_OPT=-O2 — a fixed label inside __asm__ is emitted twice
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#755 (open at 2026-12-28): the as370 messages, measured with libc370 2.28.0 and cc370 1.6.3"
  - "libc370 origin/main: src/mvs/apf/@@austep.c (SETAPF, QUITON) and src/mvs/vsam/@@vswrit.c (PUTDONE) still carry the fixed labels"
verified_on: 2026-11-05
applies_to: [libc370, cc370]
tags: [libc370, cc370, inline-asm, asm, label, optimization, o2, as370, ifo196]
related: [ECO-0042]
---

## The claim

`LIBC370_OPT=-O2 make` fails in `as370` (RC 8, `Symbol previously defined`) for
`@@austep.s` and `@@vswrit.s`. `-O1` and `-Os` (the default) build. `[tested]`

## Why

The two C sources define fixed labels inside `__asm__` statements
(`"PUTDONE\tDS\t0H\n\t"`). At `-O2` the compiler duplicates the basic block that holds
the statement, so the label appears twice in the generated assembler.

**Rule:** a label inside an `__asm__` statement must be unique per expansion, or the
sequence belongs in an `.asm` module. The compiler may copy the statement. `[inferred]`
