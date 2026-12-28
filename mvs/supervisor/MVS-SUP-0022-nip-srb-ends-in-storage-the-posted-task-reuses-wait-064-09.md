---
id: MVS-SUP-0022
title: A NIP SRB runs its last instructions in storage that the task it POSTed gives away — disabled wait 064-09 on a two-CPU IPL
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-24: event log of MVS/CE on Ferrite"
  - "Ferrite's internal tracker, as cited by the note"
  - "Source reconstruction of IEAVNP05 (PL/S statements 1230-1276), as cited by the note"
  - "GC38-1008-3, OS/VS2 Release 3.7 System Codes, p. 62 (wait state 064), as cited by the note"
verified_on: 2026-11-24
applies_to: [mvsce]
tags: [multiprocessing, nip, wait-state, wait064, srb, post, race, ieavnp05, nipsrbep, ipl]
related: [MVS-SUP-0020, MVS-SUP-0023]
---

## Symptom

Rarely, an IPL with two CPUs ends shortly after the reply to `IEA101A` with
CPU 1 in the disabled wait `00020000 80090064`. `[tested]` (MVS/CE on the
Ferrite emulator)

- Wait 064 is NIP trapping an entry to RTM; the reason byte 09 is a program
  check. The wait is the consequence, not the cause. `[manual: GC38-1008-3]`
- The program check is an operation exception at X'1B4' of the prefix page,
  which is data (the R13 slot of `FLCGRSAV`, X'180'-X'1BF'). The branch there
  is `BNE X'173'(,12)` with R12 = X'41', an instruction of the **next** module,
  now lying where the SRB's last instructions were. `[tested]`

## The window

The SRB routine, in a NIP module's storage, does in order `[tested]`: obtain
the local lock, POST through the `CVT0PT01` branch entry, release the lock,
then `LR 12,10`, `LR 14,5`, `BR 14`.

1. The POST is done while the SRB holds the lock, so the posted task cannot run
   yet.
2. The release makes it dispatchable; the other CPU is signalled.
3. The SRB still has its last instructions to execute, in the module's own
   storage.
4. The posted task finishes the module, and NIP loads the next one over it.

By the source the routine is **NIPSRBEP of IEAVNP05**: NIP schedules an SRB,
WAITs on its ECB and compares ASM's page I/O requests with completions
(`ASMIORQR` against `ASMIORQC`) round after round; the last round frees the
storage and the module ends. `[inferred]` The identification was read from the
source, not checked against storage, and the load module's exit sequence
differs from it in detail.

## Why it is rare

It needs the CPU that runs the SRB to be held for milliseconds between the
release and its `BR` while the other goes on: three instructions against
thousands. An emulator whose CPU thread the host deschedules does that; real
hardware hardly can. `[inferred]`

Measured `[tested]`:

- 108 rounds of the routine before `IEA101A` and 192 after the reply, in every
  recorded run.
- In passing runs where one CPU had the last round and wrote over it, at least
  10,250 instructions lay between the round's call and the write (median
  about 22,000).
- About 1 trap in 1,000 to 1,300 IPLs under load; 1 in 950 one at a time on an
  idle cloud host; none in 1,918 IPLs on Hercules 4.9.1.
- Deterministic reproducer (a hook that holds CPU 1's thread at X'1EA270' in a
  round after the 150th): without a bound on how far one CPU thread runs ahead,
  4 of 4 and 12 of 12 IPLs trapped on two hosts. With a bound (at most 20 ms),
  10 ms holds passed and 30 ms holds trapped again.

It is not the lost wakeup of `MVS-SUP-0020`.
