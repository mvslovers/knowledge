---
id: MVS-HERC-0003
title: Hercules without the fix of 2026-11-14 can raise the PCI of a write CCW twice — JES2 4.0 then loses blocks of 24 print lines
status: tested
platform: [mvs38j]
sources:
  - "SDL-Hercules-390/hyperion issue #906 (reproduction, CCW trace, numbers) and PR #907 (commit 34c1bc40, merged as 7607b082), PR #909 (revert), PR #910 (revert of the revert, merged 2026-11-14 12:18 UTC as abb21814), read at ingest"
  - "channel.c on hyperion develop and on tag Release_4.9.1, read at ingest"
  - "Inbox notes 2026-11-14 (mvsce project, issue #7 and internals/print-loss.md, as cited by the notes)"
verified_on: 2026-11-14
applies_to: [mvsce, mvs-docker]
tags: [hercules, hyperion, pci, channel, printer, 1403, jes2, jes2-40, starter-system, sysgen, lost-output, ccw]
related: [PM-2026-007, MVS-LNK-0002]
---

## Who is affected

| Hercules | state |
|---|---|
| released versions up to 4.9.1 | **have the fault** (`channel.c` of `Release_4.9.1` still raises the second PCI) |
| develop before `7607b082` | have the fault |
| develop from `abb21814` (2026-11-14) | fixed |

The fix was merged (#907), reverted the same day (#909) after a false
regression report, and re-applied (#910). A build of exactly `7607b082` (the
level some container images pin) contains the fix; develop from the revert up
to #910 does not. `[source]`

## Symptom

On the MVS 3.7 starter system (`HASP-II, VERSION JES2 4.0`), output printed to
a 1403 misses blocks of **exactly 24 lines** (or multiples), with no message.
The lines are never in any CCW, so this is not a printer-file problem.
`[tested]`

How often depends on timing and load `[tested]`:

| setup | loss |
|---|---|
| one instance, idle macOS host | 2 of 25 jobs of 20,000 lines |
| four instances in parallel | 84 of 100 |
| Apple `container` (Linux arm64 VM), 4.7.0, 4.9.1, `a742398`, 1 to 8 CPUs | every third group of 24, every time |
| with the fix, on `a742398` and `5648e0e7` | 0 lost, 100 of 100 jobs complete |

JES2 4.1 (the generated MVS 3.8j) lost nothing in the same test, without the
fix. Why it is immune has not been analysed. `&PRTBOPT=NO` in the starter
system's JES2PARM reduces the loss but does not remove it.

## Mechanism

JES2 4.0 prints in groups of 24 write CCWs separated by NOPs, extends the
running channel program on PCI interrupts and frees the group behind. With
`t+00e` the same PCI CSW appears twice (stat X'0080', same CCW address) at
every gap, with no PCI-flagged CCW in between; JES2 then starts the next
channel program one group too far. `[tested]`

In `channel.c` every CCW with the PCI flag raised its PCI when fetched; a write
or non-immediate control CCW also entered the prefetch table with its flags,
and after execution the prefetch loop raised the PCI a second time. `raise_pci`
replaces a PCI not yet presented, so the guest saw one or two interrupts
depending on timing. The second raise dates from 2013 (commit `accb0fc0`).
`[source: issue #906]`

## Relation to MVS-LNK-0002

MVS-LNK-0002 describes sporadic program-fetch failures where a PCI appendage
patches a running channel program. The fault here concerns write and control
CCWs. Whether it bears on that one has not been examined.
