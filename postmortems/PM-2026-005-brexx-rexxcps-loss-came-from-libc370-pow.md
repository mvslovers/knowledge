---
id: PM-2026-005
title: BREXX/370 3.0.0 was 20 % slower on REXXCPS than V2R5M3 — the C library's pow(), not the interpreter or the compiler
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/brexx370#611: the maintainer's measurements, the bisect and ablation table (throwaway TK5 container, 5 alternating rounds, all steps CC 0, JOB00360-JOB00409), the correction of an interim result, and the fix"
  - "mvslovers/libc370#754 / PR #756; brexx370 PR #619 (harness, merged as 4944f8c) and PR #624 (fix, in v3.1.0)"
  - "The host-load observations on the two V2 levels are from the inbox note; the raw data is not in a repository"
verified_on: 2026-11-05
applies_to: [brexx370, libc370, mbt]
tags: [performance, rexxcps, pow, log, benchmark, bisect, measurement, toolchain, host-load]
related: [ECO-0042, ECO-0043]
---

## Symptom

REXXCPS 2.1, 100 measurements of 100 iterations, same machine, alternating builds:
BREXX/370 3.0.0 ran at about 122,000 clauses/s, the V2R5M3 release at 140,000 to
152,000. Steady-state ratio 0.80. Both counted the same 8,041,038 instructions.

## Environment

Throwaway TK5 containers, one guest CPU, host shared with other work (load average 1.1
to 6.0). Resolution about +-5 %. REXXCPS under `IKJEFT01`. All compared builds compiled
with cc370 1.6.3.

## Wrong turns

- **Optimisation level.** `-O2` gains about 7 % and `-O0` loses about 20 %. Neither
  explains the loss.
- **A recent source fix** (the HFP overflow handling, brexx370#453). The range where
  the speed drops, `2414d58..bf63832`, changes no source at all, only `mbt.toml`.
- **The number formatting rewrite in libc370** (`__dblcvt`, 2.18.0 and 2.22.0): 2.22.0
  is still fast.
- **"The libc370 level does not matter."** An interim result, and false. The builds
  meant to use older libraries were all linked against the installed 2.28.0, because
  `mbt deploy` rebuilds without the alternate sysroot (**ECO-0043**). Seen from the
  identical module size.
- **The second V2R5M3 level** (140,000 versus 152,000). Not reproduced in containers or
  on a cloud VM. There the rate of V2 followed the host load continuously (59.5k at
  load 1.1, 39k at load 4.6 to 6.0) with no step. Its cause on the original machine is
  **open**.

## Root cause

libc370 2.23.0 gave `pow()` with an integral exponent a range check through `log()`.
BREXX called `pow(10.0, n)` for every number with decimals (**ECO-0042**).

| Build | libc370 | ratio to V2 (median) |
|---|---|---|
| BREXX before the toolchain raise (`2414d58`) | 2.8.1 | 1.120 |
| same source | 2.28.0 | 0.781 |
| same source, only `pow.c` of 2.8.1 | 2.28.0 | 0.975 |
| v3.0.0 as built | 2.28.0 | 0.821 |
| v3.0.0, only `pow.c` of 2.8.1 | 2.28.0 | 1.052 |
| same source | 2.22.0 | 1.043 |
| same source | 2.23.0 | 0.776 |

## Fix

Both sides, independent of each other: libc370 2.29.0 skips `log()` far from the limit
(libc370#754); BREXX/370 3.1.0 no longer calls `pow()` when it reads a number.

The obvious replacement, a loop of `powv *= 10.0` for the negative exponent, is **not
bit-identical**: from 10**25 up it rounds differently, and 61 of 111 probed literals
changed by up to 72 units in the last place. The fix forms the power by squaring, as
`pow()` did underneath.

The comparison is now a repeatable step (`mbt run rexxcps`, `scripts/rexxcps.py`) with
a minimum ratio.

## What carries over

- Swap one thing at a time, and prove by an artifact (module size) that it was swapped.
- A library raise is a performance change. Compare before a release.
- On a shared host only ratios within one round carry information.
