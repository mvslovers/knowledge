---
id: MVS-SUP-0010
title: After a recovered S B14 from the STOW inside CLOSE the DCB is closed and the DD can be unallocated
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#705 and PR mvslovers/libc370#710 (merged 2026-10-22): measured in throwaway MVS/CE containers"
  - "libc370 test/mvs/tstfab705.c; src/mvs/file/@@faband.c, header comment 'RETURNS (#705)' (v2.26.0)"
  - "The DCB field values are from the inbox note of the same runs"
verified_on: 2026-10-22
applies_to: [libc370, ftpd]
tags: [close, sb14, b14, stow, pds-directory, dcb, oflgs, dd, unallocate, estae, recovery]
related: [ECO-0040]
---

## The claim

`CLOSE` of a BPAM member into a PDS whose directory is full abends S B14-0C in
`IGG0201Z` (`IEC217I B14-0C`). **After a recovery routine has caught it, the data set
is already closed**: the abend does not mean that the DCB is still open or that the DD
is still held. `[tested]`

## Evidence

DCB after the abended `fclose()`:

- `OFLGS` (DCB+X'30') = X'02', not open.
- The DDNAME is back at DCB+X'28' (`E2E8E2F0F0F0F0F3`, `SYS00003`).
- The low bit of `DCBBUFCA` is on.

So a second CLOSE is a no-op, and the SVC 99 unallocation of the DD succeeds. The DD
was gone from the DSAB chain after every round, on libc370 2.10.3 and on current
libraries, and `remove()` (IDCAMS DELETE) of the PDS from the same address space
answered 0. `[tested]`

## What to do

Do not infer the state of the DCB or the DD from the fact that CLOSE abended. Read the
DCB (`OFLGS`, DDNAME) or look at the result of the unallocation. `[inferred]` from the
measurement.

## Scope

- Measured for the S B14 from the STOW. The same probe's other shapes through
  `__fabandon()` (a full-space E37-04 on a PDS member, a full sequential data set)
  also left no DD held (PR #710).
- An earlier record of a DD that stayed held after a failed `fclose()` is a different
  shape: the abend (D37) came from a WRITE during the flush, and the DCB was left open
  (`src/mvs/file/@@faband.c`, header comment on ftpd#129). This document does not
  contradict it. `[source: libc370 v2.26.0]`

The double FREEMAIN that a second CLOSE ran into is a libc370 defect, **ECO-0040**.
