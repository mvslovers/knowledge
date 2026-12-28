---
id: MVS-SMP-0021
title: RESTORE of a usermod ends RC 12 (HMA3022) while a SYSMOD it requires or supersedes is only applied — accept those first, or restore them in the same list
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/usermods zmg0003/README.md and zmg0003/test/results-package.txt at 4f738a4: throwaway TK5 and MVS/CE, 2026-11-05/06, usermod ZMG0003 (PRE(ZP60038), and a test form with PRE(UY01301,ZP60014) SUP(ZP60038))"
  - "MVS-sysgen/sysgen#65 and MVS-sysgen/sysgen README.md at 229f63d (UY16532 is accepted before ZMG0001)"
verified_on: 2026-11-05
verified_platforms: ["TK5", "MVS/CE 3.0.0"]
applies_to: [brexx370, rexx370]
tags: [smp, smp4, restore, accept, requisite, pre, sup, usermod, hma3022, hma3590, hma3652, reject]
related: [MVS-SMP-0001, MVS-SMP-0005, MVS-SMP-0017, MVS-SMP-0018, ECO-0032]
---

## The claims

1. **A usermod whose `PRE` SYSMOD is applied and not accepted cannot be restored alone**: RC 12,
   `HMA3022`, `HMA3590 --- <id> PRE`, nothing changes. With the requisites accepted the same
   `RESTORE` ends RC 0. `[tested]`
2. **A superseded SYSMOD counts the same way**: `HMA3590 --- <id> SUPED` while it is applied
   only. `[tested]`
3. **Usermods are not accepted to make this work, their requisites are.** Accepting a usermod
   requisite needs `ACCEPT ... USERMODS` (`HMA3652` without it). `[tested]`
4. **The requisite chain has to be followed to its end**, which `HMA3590` names step by step
   (MVS-SMP-0001). `[tested]`

## The evidence

`ZMG0003` with `PRE(ZP60038)`, `ZP60038` applied only: `RESTORE` RC 12, `ZP60038 PRE`, on both
systems. After accepting the chain, `RESTORE` RC 0 and `IKJPTGT` equal to before (per CSECT).

The accept list that was needed:

| System | Procedure | `ACCEPT SELECT(...) USERMODS` |
|---|---|---|
| TK5 | `SMPACC` | `ZP60014,ZP60038` (RC 4) |
| MVS/CE 3.0.0 | `SMPAPP` (there is no `SMPACC`) | `UY01186,UY01301,UY13091,UY16532,UY17021,UZ44177,UZ47575,UZ47871,UZ48384,UZ48765,UZ82014,ZP60014,ZP60038` (RC 4, 13 `HMA2270`) |

The form with `SUP(ZP60038)`:

| Accepted before the install | `RESTORE SELECT(ZMG0003)` |
|---|---|
| requisites and `ZP60038` | RC 0 |
| requisites only | RC 12, `ZP60038 SUPED` |
| nothing | RC 12, `ZP60038 SUPED` and the `PRE` ids |

## Without an ACCEPT

On TK5 the usermod and its two unaccepted requisites came out in one list
(`RESTORE SELECT(ZMG0003,ZP60014,ZP60038)`, RC 4) with the PTS `REJECT` indicator switched off,
and were applied again (MVS-SMP-0017). On MVS/CE 3.0.0 this way is not open: `RESTORE` stops at
requisites such as `UY16532` and `UY17021` that are only applied. `[tested]`

An `ACCEPT` cannot be taken back; back up the distribution libraries it changes first.

Container results, not stand results.
