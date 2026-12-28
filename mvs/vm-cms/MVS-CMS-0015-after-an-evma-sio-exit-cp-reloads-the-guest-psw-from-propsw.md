---
id: MVS-CMS-0015
title: After EVMA's SIO and SIOF exits CP reloads the guest's PSW from PROPSW — a partial assist must store it, or the guest resumes at a stale address
status: tested
platform: [vm370]
sources:
  - "Inbox note 2026-11-15: MVS/CE IPL under VM/370 CE on Ferrite"
  - "Assembler listings of CE's CP (DMKVSI, DMKDSP: DMKDSPA X'98' and X'104'), as cited by the note"
  - "DMKVMI source (the IPL simulator), as cited by the note"
  - "Ferrite's internal tracker, as cited by the note"
verified_on: 2026-11-15
applies_to: []
tags: [vm370, cp, evma, ecps-vm, vm-assist, sio, siof, propsw, dmkvsi, dmkdspa, dmkvmi, dmkvmi022e, emulator]
related: [MVS-CMS-0013]
---

## The contract

The expanded VM assist can do the front part of an instruction and then exit to
CP. After the SIO and SIOF exits (DMKVSIVS, DMKVSIEX), CP's I/O simulation
leaves through `DMKVSJ VIOEXIT/VIOEXITX/VIOEXITY → VIONWAIT → FASTDSP →
DMKDSPA`, and DMKDSPA's fast path tests `PROPSW`+1 and restarts the machine from
`PROPSW` (X'28'). `[source: listings]`

So such a partial instruction must leave `PROPSW` and X'8C'-X'8F' as the
privileged-operation interruption would: the old PSW pointing to the next
instruction, ILC 2, code 2. The other partial exits (DMKDSPB, DMKDSPCH,
DMKTMRCC/SP) do not read `PROPSW`. `[source: listings]`

## What it looks like when this is wrong `[tested]`

MVS/CE's IPL under VM/370 CE ended in `DMKVMI022E VADDR MISSING OR INVALID` and
a disabled wait. With `PROPSW` stored, MVS/CE ran to the TSO logon and `LOGOFF` with all of
EVMA.

## DMKVMI022E is not an SIO error

DMKVMI issues 022E only at its bad-device label: after DIAG X'24' for the IPL
device, when the class is not DASD, tape, CTCA or reader, or when the DIAG gives
condition code 3 and leaves a stale R1. That is before its first SIO; SIO and
TIO errors are 230E and 231E. `[source: DMKVMI, as read in the note]`
