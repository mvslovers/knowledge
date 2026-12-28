---
id: MVS-SMP-0018
title: A FUNCTION that requires a usermod which cannot be accepted applies cleanly and fails ACCEPT with RC 12 unless BYPASS(REQ) is given
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/brexx370#554 (follow-up comment of 2026-11-01): throwaway FMID TTST011 built with mbt 3.0.0-rc2, throwaway MVS/CE and TK5 containers, SMP 4 HMASMP LVL 04.48; job numbers are per container"
  - "mvslovers/mbt#328 and PR mbt#329 (the separate accept job with BYPASS(REQ), and its container runs)"
verified_on: 2026-11-01
verified_platforms: ["MVS/CE 3.0.0", "TK5"]
applies_to: [mbt, brexx370]
tags: [smp, smp4, requisite, req, pre, usermod, accept, apply, bypass, usermods, hma3022, hma3590, hma3652, ms00100, tnip800]
related: [MVS-SMP-0001, MVS-SMP-0012, MVS-LNK-0007, MVS-SMP-0021, ECO-0007]
---

## The claims

1. **APPLY checks the requisite in the CDS, ACCEPT in the ACDS** (MVS-SMP-0001). A usermod
   that is applied and cannot be accepted therefore satisfies every APPLY and no ACCEPT.
   `[tested]`
2. **`MS00100` is such a usermod on TK5 and MVS/CE**: its own requisite `TNIP800` is applied
   and not accepted. Any function with a requisite on `MS00100` applies and cannot be accepted
   without `BYPASS`. `[tested]`
3. **A zap put in with `IMASPZAP` alone does not satisfy a requisite.** SMP looks at its
   inventory, not at the module. `[tested]`
4. **`PRE` and `REQ` on the `++VER` behaved the same** in every case measured; `PRE` on a
   FUNCTION naming a usermod of another FMID is accepted by RECEIVE and APPLY CHECK. `[tested]`
5. **`ACCEPT` of a usermod needs the `USERMODS` operand** (`HMA3652` without it). `[tested]`

## The evidence

| Case | Result |
|---|---|
| APPLY CHECK, no `MS00100` | RC 12 (JOB00039) |
| APPLY CHECK, `MS00100` only as `IMASPZAP` zap | RC 12 (JOB00042) |
| APPLY CHECK, `MS00100` applied by SMP | RC 0 (JOB00045 `REQ`, JOB00048 `PRE`) |
| `PRE(MS00101)`, not present | RC 12, `--- MS00101 PRE` (JOB00050) |
| ACCEPT of the function, TK5 and MVS/CE | RC 12, `--- MS00100 REQ` |
| `ACCEPT S(MS00100)` | `HMA3652 ** SELECTED USERMOD MS00100 CANNOT BE ACCEPTED UNLESS USERMODS IS SPECIFIED` |
| `ACCEPT S(MS00100) USERMODS` | RC 12, `HMA3022`, `--- TNIP800 PRE` |
| `ACCEPT S(TTST011) BYPASS(REQ)` | `HMA3590 --- MS00100 REQ BYPASSED`, `HMA2270`, RC 04 (JOB00057) |
| RESTORE of the applied function, requisite unmet | RC 12 (JOB00053) |

The missing-requisite text at APPLY:

```
HMA3022 ** APPLY PROCESSING TERMINATED FOR SYSMOD TTST011 - REASON = MISSING/NOGO REQUISITES:
HMA3590     --- MS00100 REQ
HMA3703 ** APPLY PROCESSING TERMINATED BECAUSE FUNCTION SYSMOD TTST011 FAILED
```

## For our packages

mbt writes `[smp] prereq` as `REQ`. Since mbt#329 the install job ends after the APPLY and
the ACCEPT is a job of its own, with `BYPASS(REQ)` when `prereq` is set; RC 04 with
`--- <id> REQ BYPASSED` is then the expected end. `[source: mbt#328, mbt#329]` BREXX/370
dropped its requisite on `MS00100` again, because the function does not depend on it
(brexx370#586).

Container results, not stand results.
