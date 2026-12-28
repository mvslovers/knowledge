---
id: MVS-DASD-0005
title: Set Sector beyond the last sector of the track is a command reject on a real 3880 or 3830 — Hercules and Ferrite accept it
status: tested
platform: [mvs38j]
sources:
  - "IBM GA26-1661-9, 3880 Storage Control Description, p. 4-16 (Set Sector) and the sense chapters (command reject), as cited by the note"
  - "IBM GA26-1592-5, 3830 Model 1 and 3330 Reference, p. 29, as cited by the note"
  - "Inbox note 2026-11-18: MVS/CE 4.1 on Ferrite, and the same system on Hercules"
  - "mvslovers/ferrite crates/devices/src/dasd.rs, set_sector (public), read at ingest"
  - "SDL-Hercules-390/hyperion ckddasd.c on develop, case X'23' (public), read 2026-12-28"
verified_on: 2026-11-18
applies_to: []
tags: [dasd, set-sector, ccw-23, rps, 3380, 3350, 3330, 3375, 3340, command-reject, unit-check, iea000i, hercules, ferrite, emulator]
related: [MVS-DASD-0006]
---

## The architecture `[manual]` (as quoted, see sources)

Set Sector (CCW X'23') carries one sector byte, validated before the command is
executed. An invalid argument ends with channel end, device end and unit check,
and command reject in sense byte 0, bit 0.

| Device | valid arguments |
|---|---|
| 3330, 3350 | 0-127 |
| 3340, 3344 | 0-63 |
| 3375 | 0-195 |
| 3380 (all models) | 0-221 |

X'FF' is valid on each: a no-op that loses the orientation. The 3380 models
differ in cylinder count, not in track length, so none needs a sector above
221.

## The emulators

- **Hercules** does not command-reject a sector beyond the track: MVS/CE 4.1,
  which sends one, works on it. `[tested]` Its Set Sector checks the device
  type, the command chain and the count, not the value of the argument.
  `[source: ckddasd.c]`
- **Ferrite** command-rejected such an argument, as the manual says, when the
  note's trace was taken; it now accepts it like Hercules, treating it as
  X'FF'. `[source: dasd.rs]`

## Consequence

A channel program that sends a sector beyond the track works on both emulators
and would fail on the real control unit (`IEA000I ... CMD,23` with command
reject). MVS/CE 4.x has one: `MVS-DASD-0006`. A clean run under an emulator does
not show that a channel program is valid.
