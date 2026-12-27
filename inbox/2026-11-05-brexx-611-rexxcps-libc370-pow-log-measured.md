# REXXCPS loss in BREXX/370 3.0.0 = libc370 >= 2.23.0 pow() calling log(); mbt deploy rebuilds without the PATH sysroot

Source: brexx370#611 (REXXCPS 12-20 % slower than V2R5M3), 2026-11-04/05.
Platform: own throwaway TK5 containers (local, no `--host`), image `ghcr.io/mvslovers/tk5@sha256:2e4210c4...c14c6`,
guest 1 CPU, host i7-10710U with 4 vCPU shared with other work (loadavg 1.1-6.0). Container results, not stand
results. The maintainer approved this inbox entry (2026-11-05).
Raw data and logs are not in a repository (`final.json`, `bisect.sh`, `bis-*.log`, `micro.json`).

## (a) libc370 >= 2.23.0: pow() with an integral exponent calls log() for a range check

**Finding.** From libc370 v2.23.0 (commit `6eeb763`, "math: exp() with argument reduction; pow(), atan2(), log(0),
frexp(0)", libc370#389) `pow()` with an integral exponent calls `log(fabs(x))` in `ipow()` as an overflow check before
it multiplies; before, `pow.c` was a short multiplication loop. BREXX `_Lisnum` (`lstring/lstring.c`, the
`exponent < 0` branch, `powv = pow(10.0, (double) -exponent)`) calls `pow(10.0, n)` for **every** literal with
decimals, so every real-number conversion pays for a `log()`. Effect: BREXX real arithmetic about 2.4x slower;
REXXCPS about -32 % against the build with the old `pow.c`. Integer, string, parse and call paths are unchanged.
(The positive-exponent branch of `_Lisnum` already uses a plain loop, not `pow()`.)

BREXX got the new libc370 with `5cb2455` "Toolchain: raise to libc370 2.28.0, pin cc370 1.6.3 (#441)" (PR #457,
2026-10-31). The BREXX source between `2414d58` (before #457) and `bf63832` (#457) differs only in `mbt.toml`.

**Evidence (all builds with host cc370 1.6.3; only libc370 or the BREXX source changes; 5 rounds, build order
alternating per round, all steps CC 0, jobs JOB00360-JOB00409, `PARSE VERSION` of every run in `final.json`;
100 x 50 REXXCPS under IKJEFT01):**

| Build | BREXX source | libc370 | median clauses/s | ratio to V2 (median) |
|---|---|---|---|---|
| V2 | V2R5M3 L02 (JCC, release) | - | 57057 | 1.000 |
| S3 | `afe6a2d` (last before #457) | 2.8.1 | 66173 | 1.160 |
| B3 | `2414d58` | 2.8.1 | 63932 | 1.120 |
| B3N | `2414d58` | **2.28.0** | 44571 | **0.781** |
| L281 | v3.0.0 | 2.8.1 | 65988 | 1.157 |
| T1 | v3.0.0 as built | **2.28.0** | 46833 | **0.821** |
| T1P | v3.0.0 | 2.28.0, only `pow.c` from v2.8.1 | 60023 | 1.052 |
| B3P | `2414d58` | 2.28.0, only `pow.c` from v2.8.1 | 55620 | 0.975 |
| B2220 | `2414d58` | 2.22.0 | 59482 | 1.043 |
| B2230 | `2414d58` | 2.23.0 | 44291 | **0.776** |

- **Bisect over libc370 releases** (BREXX `2414d58` on each libc370 tag, micro-benchmark): v2.8.1, v2.9.0, v2.17.0,
  v2.18.0, v2.22.0 fast (12-20 us per iteration), v2.23.0 and v2.28.0 slow (32-40 us). Between v2.22.0 and v2.23.0
  exactly one commit touches the math code: `6eeb763`. The `__dblcvt` rewrite (v2.18.0, v2.22.0) is not the cause.
- **Ablation:** libc370 2.28.0 with only `src/math/pow.c` replaced by the v2.8.1 version: v3.0.0 goes from 0.82 to
  1.05 (T1 -> T1P), `2414d58` from 0.78 to 0.975 (B3N -> B3P).
- **Micro-benchmark** (20 operations, us per iteration, 3 rounds alternating): only real arithmetic is slow.
  `x*1.0001` 33-40 instead of 14-17, `x+1.1` 32-40 instead of 12-15, real DO loop 32-41 instead of 13-17; with the
  old `pow.c` (T1P) 15, 14, 13.
- Not separated: how much of the `pow()` cost is the `log()` call itself and how much is the rest of the new `pow()`.
- Resolution of the measurement about +-5 % (1 guest CPU, wall clock `time('R')`, shared host). All differences
  quoted above are 30-40 %.
- The maintainer's own measurement (not reproduced here, other machine): V3/V2 = 0.80 in the stable state, three rounds
  0.799 / 0.801 / 0.800, both 8,041,038 instructions.

**State of the fix.**
- libc370#754 (milestone 2.29.0), PR #756, merged into `main` as `c511a46`: `ipow()` skips `log()` unless
  `|y| * (|e| + 1) >= 252`, where `|x| = m * 2**e` from `frexp()`; below that the result stays under 2**252, under the
  HFP maximum. `log()` is only used near the limit. At the time of writing `c511a46` is on `main` and in no tag yet
  (latest tag v2.28.0).
- BREXX side: replace `pow(10.0, n)` in `_Lisnum` by a loop, tracked under brexx370#611 (3.1.0).
- Release hurdle: `mbt run rexxcps` (brexx370 `scripts/rexxcps.py`, PR #619, `master` 4944f8c) compares REXXCPS
  of a candidate build against `v3.0.0` on a throwaway TK5. Accepted run: V3/V2 median of round ratios 0.797,
  hurdle `--min-ratio 0.90` FAILED, exit 1 (the wanted result for v3.0.0), jobs JOB00043-JOB00050.

**The maintainer's "two levels" question (V2 at 140,000 vs 152,000 cps).** Not reproduced on the container. V2 over 16
measurements (JOB00055-JOB00400) ranges from 39.1k to 61.8k clauses/s and follows the host load continuously
(loadavg 1.1: 59.5k/61.8k; 2.5-2.8: 47.7k-52.3k; 3.5-3.9: 42.1k-47.3k; 4.6-6.0: 39.1k-40.2k). Over 168 runs the rate
normalised to the build median correlates with host load at -0.46. No step with run order, job number or the first
run after IPL. V3 (T1, 21 measurements) falls continuously too. This does not rule out a memory-layout effect on the
maintainer's machine; it could not be seen here, and the measurement error on a loaded shared host would hide an 8 % step.
To test it: a quiet host (loadavg < 1.5) and many runs in fixed order.

## (b) `mbt deploy` rebuilds first; a sysroot in PATH must apply to `build` and to `deploy`

**Finding.** `mbt deploy` builds again before it deploys. When the libc370 under test is selected through a sysroot
in PATH (a `cc370` installation with `include/` and `lib/libc.a` of a different libc370 version), that sysroot must be
in effect for **both** `mbt build` and `mbt deploy`. Otherwise the deployed binary is not the one that was built
and measured, with exit 0 and a plausible number: the failure comes by answering.

**Check.** The size of `build/BREXX` after the deploy. For v3.0.0: libc370 2.8.1 gives 841625 bytes, 2.28.0 gives
861625 bytes. Compare the size after the deploy with the size after the build. Also `rm -rf build` after changing
the libc370 or the sources; a rebuild over an old `build/` keeps stale objects.

**The case where it showed.** In the first toolchain axis (REXXCPS, 2026-11-05 01:16) the builds "libc370 2.6.0 /
2.8.1 / 2.28.0 built with -O1" all landed at 0.92-1.03 against T1 and were read as "libc370 is not the cause". They
were all linked against the host libc370 2.28.0: BREXX size identical to T1 (861625 bytes). First the rebuild ran without
`rm -rf build`, then `mbt deploy` rebuilt on its own without the PATH sysroot. That statement was wrong and was
corrected in the result of 2026-11-05 06:08. Invalid and rebuilt or dropped: L281 (old), L260, LO1, T1P (old),
B3P (old), B2120, B2150, B2220 (old). The `-O2` (+7 %) and `-O0` (-20 %) values of that axis are not affected,
they did not vary the library. All numbers in (a) come from builds whose size after the deploy was checked against
the build. The mbt version used was not recorded; not re-checked whether a later mbt behaves differently.

## (c) libc370 with -O2 does not build

libc370 built with `-O2` (`LIBC370_OPT=-O2`) fails in as370 with duplicated labels (`@@vswrit.s`): fixed labels in
`__asm__` in the libc370 sources (`@@vswrit.c`, `@@austep.c`), and `-O2` duplicates the basic block. Tracked in
https://github.com/mvslovers/libc370/issues/755 (milestone 2.29.0). Not a cc370 defect.
