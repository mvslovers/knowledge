---
id: MVS-LNK-0007
title: dsn(volser) in LNKLST00 needs usermod MS00100 in IEAVNP03 — without it the parenthesis is part of the data set name (IEA327I)
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/brexx370#554 (comments of 2026-11-01): throwaway MVS/CE 3.0.0 and TK5 containers, one IPL per case; control with SYS2.TESTLNK (JOB00038/39/43), MS00100 as IMASPZAP (JOB00037-39) and as a SYSMOD (JOB00044, JOB00058-64); job numbers are per container"
  - "MS00100 MCS, REWORK(20230906): MVS-sysgen/sysgen usermods/MS00100.jcl at 229f63d, identical to the member MS00100 of tape/usermods.het in Jay Moseley's mvsInstallationResources.tar.gz (MD5 129898e0f0881078448358553bc6b4c1)"
  - "MVS-sysgen/sysgen#65 (BREXX.LINKLIB(MVSRES) and BREXX.LINKLIB(******) on MVS/CE with MS00100)"
verified_on: 2026-11-01
verified_platforms: ["MVS/CE 3.0.0", "TK5"]
applies_to: [brexx370, mbt]
tags: [lnklst, lnklst00, linklist, volser, ms00100, ieavnp03, nip, ipl, iea327i, usermod, tnip800, zp60017]
related: [MVS-LNK-0006, MVS-LNK-0001, MVS-SMP-0018, MVS-SMP-0023, ECO-0032]
---

## The claims

- **The `SYS1.PARMLIB(LNKLST00)` form `dsn(volser),` is not something a stock NIP
  understands.** The usermod `MS00100`, a zap of the NIP module `IEAVNP03`, adds it.
  Without it the whole string, parenthesis included, is taken as the data set name:
  `IEA327I LINK LIBRARY DATA SETS NOT FOUND`, the entry is dropped. This holds even for
  a library that is cataloged in the master catalog. `[tested]` (MVS/CE 3.0.0)
- **TK5 has `MS00100`** (`LIST CDS SYSMOD(MS00100)`: `USERMOD REC APP`, `PRE
  VER(001)=TNIP800`, `SZAP=IEAVNP03`; not accepted). **MVS/CE 3.0.0 does not.** `[tested]`
  Later MVS/CE releases are built differently and apply it (MVS-SMP-0023). `[source]`
- **`(******)` means the system residence volume** (rework of 2023). `[source: MCS]`
  Measured working on MVS/CE with the usermod. `[tested]`
- **It is not `ZP60017`.** `ZP60017` zaps `IEAVNP13` (master trace table subpool) and is in
  both images; it has nothing to do with the link list. `[tested]` `[source]`

## The evidence

MVS/CE 3.0.0, stock `IEAVNP03`, one IPL per entry:

| `LNKLST00` entry | Result |
|---|---|
| `SYS2.TESTLNK,` (master catalog) | loaded, no message; `PGM=TESTMOD` RC 0 |
| `SYS2.TESTLNK(MVS000),` | `IEA327I` naming `SYS2.TESTLNK(MVS000)`; S806 |
| `BREXX.LINKLIB(MVSRES),` | `IEA327I` naming `BREXX.LINKLIB(MVSRES)` |

With `MS00100` in `IEAVNP03`, applied by SMP or only zapped with `IMASPZAP`, the same
`BREXX.LINKLIB(MVSRES),` gives no `IEA327I` and `PGM=BREXX` runs without `STEPLIB`.

`idrdump370` on `IEAVNP03` tells whether a system has it: `HMASPZAP csect=IEAVNP03
date=23249 zap=MS00100` on TK5, no zap entry on MVS/CE 3.0.0. An `IMASPZAP` zap is enough
for NIP, but not for an SMP requisite (MVS-SMP-0018).

## Details of the usermod

From the MCS: `++USERMOD(MS00100) REWORK(20230906)`, `++VER(Z038) FMID(EBB1102)
PRE(TNIP800)`, `++ZAP(IEAVNP03) DISTLIB(AOSC5)`. Original by James Purdy (SPLA file 030),
reworked by Jay Moseley (2020) and Rob Prins (2023). It takes effect at the next IPL.

The zap looks for the closing parenthesis exactly seven bytes after the opening one
(`CLI 7(@10),C')'`), so the volume serial has six characters. `[source: MCS]` Shorter
serials were not tried. `[assumed]` that they do not work.

## Not established

- The other way without the usermod, cataloging the library in the master catalog, is in
  MVS-LNK-0006. It cannot be combined with a user catalog alias of the same high-level
  qualifier (`IDC3013I`). `[tested]` (brexx370#554)

Container results, not stand results.
