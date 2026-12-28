---
id: MVS-HERC-0005
title: The TK4- JES3 system runs on the Ferrite emulator — paging on 3340-70, data sets on 3375, 3380-E and 3390-2, read-only bases with shadow files
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-30: measured on Ferrite branch cloud/ibm3375 84c83cb, JES3 job 0677"
  - "mvslovers/ferrite docs/reference/devices.md and configuration.md (public), read at ingest for the attachment rules, the readonly/shadow keys and shared DASD"
verified_on: 2026-11-30
applies_to: []
tags: [ferrite, emulator, tk4, jes3, 3340, 3375, 3380, 3390, 3830, 3880, 3990, cckd, shadow-files, page-data-set, iea317a]
related: [MVS-HERC-0006]
---

This is about the Ferrite S/370 emulator (mvslovers/ferrite), not Hercules.

## The system

The TK4- JES3 complex, system A (JES3 global, main `TK4A`), from the release's
base volumes with their Hercules shadow files merged by
`dasdcopy -o CCKD base sf=shadow out`.

## Devices that the volumes need `[tested]`

| Units | Volumes | Device type | Behind |
|---|---|---|---|
| 160, 161 | PAGE00, PAGE01 | 3340-70 | 3830 (on a 3830-2 a 3340 has no Sense ID) |
| 170, 270, 271 | WORK01, PUB001, PUB011 | 3375 | 3880 |
| 280, 281 | PUB002, PUB012 | 3380-E | 3990 |
| 291 | PUB013 | 3390-2 | 3990 |

All page data sets are on the two 3340s: without a 3340, NIP stops at
`IEA317A SPECIFY UNIT FOR SYS1.PAGELPA ON PAGE01`. `[tested]` The 3380-E
behind a 3990 was the rule of the measured build; current Ferrite also attaches
it to a 3880 with an attachment feature (`devices.md`). `[source]`

## Shadow files

With `readonly = true` and `shadow = "shadow/<name>_*.<ext>"` on every CKD
device the base images are not written; writes land in shadow file 1.
`[tested]`

## Result `[tested]`

NIP passes, `IEA940I` lists PAGELPA, PAGECSA, DUPLEX, PAGEL01 and PAGEL02 on
the 3340s, `IEA370I PRIMARY SUBSYSTEM SELECTED IS JES3`, `IAT3100 JES3 3.0.0
SYSTEM WARMSTART`. A job that wrote, compared and read back a data set on each
of 170, 270, 271, 280 and 291 ran all 20 steps with COND CODE 0000; no base
file changed.

## The second system

As of the note's date (2026-11-30) system B (the JES3 local) was still open: it
needs DASD shared between the two machines, which Ferrite did not have then.
Ferrite's documentation now describes shared DASD (`ckd-remote`, served by a
`[device-server]`). `[source: configuration.md, devices.md]`

Operating notes are in `MVS-HERC-0006`.
