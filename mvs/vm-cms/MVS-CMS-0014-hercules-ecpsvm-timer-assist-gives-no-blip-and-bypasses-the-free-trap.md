---
id: MVS-CMS-0014
title: Hercules ECPSVM on VM/370 CE — the timer assist gives no CMS blips, and Hercules runs DSP1 and DSP2 despite CE's free trap unless NOTRAP is set
status: tested
platform: [vm370]
sources:
  - "Inbox note 2026-11-15: Hercules SDL 4.x with ECPSVM YES, as a black box"
  - "s390guy/vm370 issue #189 (public): HRC035DK in OPTIONS COPY, the free-trap bypass and ECPSVM YES NOTRAP"
  - "SDL-Hercules-390/hyperion ecpsvm.c on develop (trap detection, sysblk.ecpsvm.freetrap, ECPSVM YES TRAP/NOTRAP), grepped at ingest"
verified_on: 2026-11-15
applies_to: []
tags: [vm370, hercules, ecpsvm, ecps-vm, timer-assist, blip, set-assist, free-trap, hrc035dk, fretrap, dmkcpi977i, notrap, emulator]
related: [MVS-CMS-0013]
---

## No blips with the timer assist

With `ECPSVM YES` on Hercules, CMS `BLIP` produced **0 blips** while the timer
assist was on; only `SET ASSIST NOTMR` gave them (0.485 per virtual second). Location
X'50' fell by about the total time, not the virtual time. `[tested]`

So Hercules cannot serve as a reference for the timer assist's values. CP's own
moves of `MICVTMR` with page 0 were the same as on Ferrite. The cause in
Hercules is not analysed. See `MVS-CMS-0013`.

## CE's free trap and Hercules

- CE's local change HRC035DK (`&FRETRAP SETB 1` in OPTIONS COPY) replaces
  DSP1, DSP2, UNTFR, FREEX and FRETX with no-ops at IPL (`DMKCPI977I`).
  `[source]`
- Hercules' ECPS:VM detects the trap and still runs DSP1 and DSP2 (`ECPSVM
  STAT` counts them). `ECPSVM YES NOTRAP` keeps CE's no-ops. `[source:
  ecpsvm.c; explained by its author in vm370#189]`
- An emulator that executes the no-ops as written does not run DSP1/DSP2 in its
  assist on CE as shipped. A comparison with Hercules has to set `NOTRAP`, or
  use a CP built with `&FRETRAP SETB 0`. `[inferred]`
