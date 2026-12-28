---
id: MVS-CMS-0013
title: What VM/370 CE's CP expects of the ECPS:VM virtual interval timer assist — real code X'0100', assumed with the CP assist, and a timer word that follows page 0
status: tested
platform: [vm370]
sources:
  - "SY20-0886-1, VM/370 System Logic and Problem Determination Vol. 1, Appendix A pp. 1-409 to 1-422 (p. 1-421 for the external code), as cited by the note"
  - "Assembler listings of CE's CP (DMKPSA, DMKDSP, DMKLOG, DMKPTR, DMKRPA, DMKMCH), as cited by the note; offsets are listing LOCs, listings not in any repository"
  - "Ferrite's internal tracker, as cited by the note"
  - "Inbox note 2026-11-15: measured on Ferrite main 2c1f483 to 9e5ca21 with VM/370 CE V1R1.2"
verified_on: 2026-11-15
applies_to: []
tags: [vm370, cp, ecps, ecps-vm, vm-assist, interval-timer, timer-assist, micvtmr, vmtimer, dmkdsp, dmkpsa, dmklog, blip, emulator]
related: [MVS-CMS-0001, MVS-CMS-0014, MVS-CMS-0015]
---

VM/370 Release 6 with IBM's PLC as built in VM/370 CE V1R1.2 (UP,
`&VIRREAL 1`). Not MVS.

## The real interrupt is code X'0100', not X'0080'

When the assist cannot present an expired virtual interval timer to the virtual
machine, it presents an external interruption to the real machine with code bit
7 on and bits 0-6 off. `[manual: SY20-0886-1 p. 1-421]` CP's external FLIH
(DMKPSA) tests the high byte for X'01' and goes to DMKDSPE, which queues an
XINTBLOK with code X'0080' **for the guest**. `[source: listings]` X'0080' is
the virtual code, not the real one.

Measured with CP `DCP` of the counters DMKDSPEC and DMKDSPIT (`[tested]`): with
the timer assist both rise with CMS `BLIP`; with `SET ASSIST NOTMR` or with the
VM assist alone DMKDSPEC stays 0.

## CP assumes the timer assist whenever the CP assist is there

DMKLOG sets `VMMCR6` X'01' (timer assist) only when the CP assist is available,
and DMKDSP then skips its own update of virtual location X'50' when `VMMCR6`
X'81' is on. `[source: listings]` So an emulator that offers the CP assist
without the timer assist leaves every guest's interval timer standing; on
Ferrite in that state CMS `BLIP` gave no blips. `[tested]`

## The word the assist decrements (`MICVTMR`)

- **At logon** DMKLOG stores `AVMREAL` for every user that is not V=R: 0 on CE,
  or the V=R user's VMBLOK address. The right pointer (guest page 0 + X'50', or
  `VMTIMER` at VMBLOK+X'6C') is set only later, by DMKPTR, DMKRPA, DMKMCH or
  `SET ASSIST TMR`. `[source: listings]` Real word 0 is CP's restart new PSW and
  VMBLOK+0 is `VMQFPNT`. In a diagnostic run the target was only guest X'50'
  (262,138 times) or `VMTIMER` (6), so the window was not reached there.
  `[tested]`
- **Page 0 stolen:** CP copies guest X'50' to `VMTIMER` and points `MICVTMR` at
  VMBLOK+X'6C'. **Page 0 back:** CP restores X'50' from `VMTIMER` and points at
  the frame + X'50'. `[source: listings]`
- Measured with 1 MiB and 2 MiB of real storage `[tested]`: the pointer moved
  as described, `VMTIMER` did not change while the user idled, every one of 8
  page-ins restored it exactly, and the assist decremented it for users running
  with page 0 out.

An emulator's assist therefore has to decrement whatever `MICVTMR` names, when
that is a legitimate timer word. `[inferred]`
