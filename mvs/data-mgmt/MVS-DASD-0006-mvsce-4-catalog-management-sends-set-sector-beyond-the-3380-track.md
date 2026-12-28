---
id: MVS-DASD-0006
title: MVS/CE 4.0 and 4.1 catalog management sends Set Sector values beyond the last sector of a 3380
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-18: traces on the Ferrite emulator of MVS/CE 3.1.0, 4.0.0 and 4.1.0; SMP tape comparison"
  - "Ferrite's internal tracker, as cited by the note"
  - "MVS-sysgen/sysgen commit f3dea88 (installMVS V8), read at ingest: jcl/smpjob04.jcl changes SMPPTFIN from VOL=SER=J90009 to J90012"
  - "IBM z/OS DEVTYPE, Device characteristics information (DEVTAB), for the overhead values, as cited by the note"
verified_on: 2026-11-18
applies_to: [mvsmf, mbt]
tags: [dasd, set-sector, 3380, catalog, igg0clag, dvcovnk, ieczdtab, sgiec0dt, iea000i, iec331i, mvsce, vsam]
related: [MVS-DASD-0005]
---

## Symptom

On an emulator that enforces the 3380's sector range, a data set allocation that
reaches the user catalog on PUB000 (3380, device 180) fails: `IEA000I
180,CMD,23,0E00,,,PUB000`, `IEC331I 028-002`, and through mvsMF
(`POST /restfiles/ds`) HTTP 500 "Dynamic allocation Error". On Hercules it
succeeds, because Hercules accepts the value (`MVS-DASD-0005`). `[tested]`

## Which releases `[tested]`

The same allocation on each release, every Set Sector to device 180 traced
(49 per run, same pattern in all three):

| MVS/CE | highest sector | beyond 221 |
|---|---|---|
| 3.1.0 | 101 | no |
| 4.0.0 | 240 | yes |
| 4.1.0 | 240 (same values as 4.0.0) | yes |

A full `LISTCAT` sends 255.

## What exposed it

One constant in the device characteristics table changed: `DVCOVNK` (overhead
of a block without key, `DVCT`+08, built by SGIEC0DT into CSECT IECZDTAB) went
from 0 to 32 for the 3380, with the PTF tape J90012 of installMVS V8 (= MVS/CE
4.0.0), in the 3375/3380/3390 modulo-DASD usermods. `[tested]` 32 is the right
value for a 3380, so setting it back is not a clean fix.

The access methods compute the sectors right with it (a dense QSAM read reached
at most 211). Only catalog management goes beyond 221, so the fault is in its
sector computation (IEC0SCR1 / UTRKCALC as the catalog path uses them).
`[inferred]` Not traced instruction by instruction.

## Scope

- 3390 (`DVCOVNK` 34, deliberately, for the usermods' own routine): a dense
  catalog stayed in range (highest 105). `[tested]`
- 3375: not tested. 3350, 2314: not modulo devices, not affected. `[inferred]`
