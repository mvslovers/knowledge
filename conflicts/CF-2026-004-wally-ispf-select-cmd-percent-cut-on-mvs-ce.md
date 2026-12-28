---
id: CF-2026-004
title: Does Wally ISPF's SELECT CMD(%name parm) drop the last parameter character on MVS/CE?
status: disputed
platform: [mvs38j]
sources:
  - "MVS-TSO-0010: reproduced 2026-11-16 in a throwaway MVS/CE 3.0.0 container"
  - "mvslovers/sdsf issue #25, point 10, status of 2026-12-15"
verified_on: 2026-12-28
applies_to: [sdsf]
tags: [ispf, wally, ispexec, select, cmd, percent]
related: [MVS-TSO-0010]
---

## The two positions

**A.** [[MVS-TSO-0010]]: on MVS/CE 3.0.0 with Wally ISPF V2.2.000,
`SELECT CMD(%ZZECHO ABCDEF)` passed `ABCDE`. `[tested, 2026-11-16]`

**B.** `mvslovers/sdsf` issue #25, point 10, 2026-12-15: reproduced on TK5,
"MVS/CE: not reproduced". The issue names neither the image nor the ISPF level
of that run. `[tested as reported]`

## What would settle it

Run the four call forms of [[MVS-TSO-0010]] on the current MVS/CE image and on
MVS/CE 3.0.0, and record the image digest and the ISPF level of each. The two
runs may differ in the image: that is the variable to find.
