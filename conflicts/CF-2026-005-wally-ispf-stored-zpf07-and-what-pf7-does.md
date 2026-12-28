---
id: CF-2026-005
title: Does a ZPF07 stored in the application profile change what PF7 does in a Wally ISPF dialog?
status: disputed
platform: [mvs38j]
sources:
  - "MVS-TSO-0009: measurement of 2026-11-16 in a throwaway MVS/CE 3.0.0 container"
  - "mvslovers/sdsf issue #25, point 12, text and status of 2026-12-15"
verified_on: 2026-12-28
applies_to: [sdsf]
tags: [ispf, wally, pf-keys, zpf, vput]
related: [MVS-TSO-0009]
---

## The two positions

**A.** [[MVS-TSO-0009]]: with `ZPF07 = HELP` in the ISF profile, PF7 in a dialog
under applid ISF ended the `DISPLAY` with RC 0, `.PFKEY` PF07 and `ZVERB` blank,
which is the Help-key return. `[tested, 2026-11-16]` The same issue's point 12
states that a stored `ZPF07 = HELP` changes what PF7 does.

**B.** The status line of the same point, 2026-12-15: "A VPUT of ZPF07 did not
change what PF7 does in the runs of 2026-12-15." `[tested as reported]` The
system, image and call sequence of those runs are not given.

## What would settle it

One dialog under `NEWAPPL(ISF)` with a clean profile: read `ZPF07`, press PF7,
`VPUT` `ZPF07 = HELP`, press PF7 in the same dialog, leave it, start it again and
press PF7. Record the image and the ISPF level. The open variable is whether the
stored value takes effect at once or only when the application starts.
