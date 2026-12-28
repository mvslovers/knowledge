---
id: MVS-HERC-0004
title: Automating tape mounts under Hercules — MVS asks in three forms, and a second devinit of the mounted tape during OPEN abends 137-0C
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-13: mvsce project, stages S2 to S4 of the automated Jay Moseley sysgen (driver/mvsce/mvs.py), Hercules 4.10.0.11800, console logs s2.log and s4.log, as cited by the note"
verified_on: 2026-11-13
applies_to: [mvsce]
tags: [hercules, tape, devinit, mount, ief238d, ief233a, iec501a, igf991e, iec022i, abend137, automation, console]
related: [MVS-HERC-0001]
---

## The three forms `[tested]`

| Message | When | Answer |
|---|---|---|
| `IEF238D job - REPLY DEVICE NAME OR 'CANCEL'.` after `IEF244I ... UNABLE TO ALLOCATE` and `IEF247I ... 170,171 OFFLINE` | the drive is offline (first tape job after an IPL) | `devinit` the tape, then reply `170` |
| `IEF233A M 170,J90012,,SMPJOB04,SMP` (no reply id) | drive online, mount at allocation | `devinit` only |
| `IEC501A M 170,PTFS20,SL,6250 BPI,` (no reply id) | drive online, mount at OPEN | `devinit` only |

## The trap: `IEC022I 137-0C`

After `IEF238D` and the reply, MVS still issues `IEF233A M 170,<volser>` for the
tape just mounted. **A second `devinit 170` of the same file at that point ends
the OPEN** with
`IEC022I 137-0C,IFG0552R,...` and `IEF450I ... ABEND S137`. `[tested]`

Automation has to remember what is on the drive and skip the `devinit` when the
requested volume is already there. The drive is empty again after
`IEF234E K 170,...` or `IEC502E K 170,...`. `[tested]`

## A missing mount shows itself

An unanswered mount is repeated as `IGF991E MOUNT PENDING FOR DEVICE 170` after
about 3.5 to 6 minutes. `[tested]`
