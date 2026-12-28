---
id: ECO-0042
title: libc370 2.23.0 to 2.28.0 — pow() with an integral exponent calls log() on every call, which made BREXX/370 real arithmetic about 2.4 times slower
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#754 (closed) and PR #756 (c511a46); libc370 src/math/pow.c at v2.28.0 and v2.29.0; CHANGELOG 2.29.0; tag v2.29.0 contains c511a46"
  - "mvslovers/brexx370#611: bisect over libc370 releases and pow.c ablation, throwaway TK5 container, jobs JOB00360-JOB00409 (container-local)"
  - "brexx370 PR #624 (in tag v3.1.0), lstring/lstring.c at v3.1.0; BREXX/370 v3.1.0 release notes"
verified_on: 2026-11-05
applies_to: [libc370, brexx370]
tags: [libc370, pow, log, hfp, math, performance, brexx, rexxcps, s0cc]
related: [PM-2026-005, ECO-0043, ECO-0044]
---

## The claims

1. **From libc370 2.23.0 (`6eeb763`, libc370#389) `pow()` with an integral exponent
   computed `y * log(fabs(x))` first**, to refuse a result above the HFP maximum before
   the multiplications could end in S0CC. Before, an integral exponent was a plain
   multiplication loop. `[source: libc370 v2.28.0, v2.8.1]`
2. **The `log()` is paid on every call**, also for `pow(10.0, 3)`. Code that uses
   `pow(10.0, n)` to scale decimal numbers pays it for every conversion. `[tested]`
3. **Fixed in 2.29.0:** the size is bounded from the binary exponent (`frexp()`), and
   `log()` is called only when `|y| * (|e| + 1) >= 252`, where `|x| = m * 2**e`.
   100,000 calls of `pow(10.0, 3)`: 2.7 s of CPU before, 0.4 s after. Results, `ERANGE`
   and `HUGE_VAL` are bit for bit those of 2.28.0. `[tested]` (CHANGELOG 2.29.0)

## The case that showed it

BREXX/370 3.0.0 links libc370 2.28.0 and called `pow(10.0, n)` for every number with
decimals. Same compiler, same BREXX source, only the C library swapped
(microseconds per iteration):

| libc370 | `x*1.0001` |
|---|---|
| 2.22.0 and older | 12-20 |
| 2.23.0, 2.28.0 | 32-40 |
| 2.28.0 with `pow.c` of 2.8.1 | 14-15 |

Integer, string, parse and call operations did not change. How much of the cost is the
`log()` call and how much the rest of the new `pow()` was not separated.

**BREXX/370 3.1.0 no longer calls `pow()` when it reads a number**; it forms the power
of ten by squaring. The `**` operator still uses `pow()`, and 3.1.0 still pins libc370
2.28.0. `[source: brexx370 v3.1.0]`

The investigation, including a measurement axis that was wrong, is **PM-2026-005**.
