---
id: MVS-SUP-0020
title: MVS 3.8j with two CPUs can put both CPUs into the enabled wait with work queued — the lost wakeup, its three shapes and its rate
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-12: dumps and PC-hit logs of MVS/CE 3.0.0 on Ferrite"
  - "Ferrite's internal tracker, as cited by the note"
  - "Dave Kreiss' MVSBLD source (IEAVEDS0, IEAVEMS0, IEAVELK), as cited by the note"
  - "mvslovers/mvs-docker mvsce/Dockerfile (public): the separate two-CPU stall under 'Not to confuse with'"
verified_on: 2026-11-12
applies_to: [mvsce]
tags: [multiprocessing, mp, smp, two-cpus, dispatcher, lost-wakeup, wait-state, ieaveds0, ieavems0, za18849, sigp, hang, nip]
related: [MVS-SUP-0021, MVS-SUP-0022, MVS-SUP-0023, MVS-SUP-0024]
---

## Symptom

With two CPUs, MVS 3.8j (MVS/CE 3.0.0) sometimes stops: both CPUs show the
enabled wait `070E0000 00000000` and nothing runs, although there is work to
do. `[tested]`

- Where it was seen: in NIP before `IEA101A`. `[tested]`
- What releases it: an interruption from outside, for example `D A,L` on
  Hercules. `[tested]`
- Not an emulator fault: seen on Ferrite and on Hercules SDL 4.9.1. The rate
  depends on the host preempting the CPU threads. `[tested]` The patterns below
  were classified on Ferrite only; the Hercules side was not analysed beyond
  the same symptom.

## Counts, as of the note's date (Ferrite)

| Series | IPLs | stalls |
|---|---|---|
| without PC-hit log | 6,485 | 39 (39 of 40 dumps are shape A) |
| with PC-hit log | 3,822 | 24 (all shape A) |

`[tested]` Shape B was caught in 3 logged stalls (and in one earlier dump),
shape C in 1, in about 47,000 IPLs in total. The pass and A counts of those
series were not recounted in the note.

## Common core of the three shapes

IEAVEDS0's path at the end of a task scan (DS092: release the local lock; then
DS093: `PSAANEW = PSAAOLD`) goes on **below** the current ASCB (DS054) and does
not test the current ASCB's own work again: local SRB queue (LSMQ), local SPL,
ready TCBs. IEAVEMS0's APAR `ZA18849` shortcut (no SIGP when the target CPU's
current ASCB has at least the priority of the input ASCB) assumes that a CPU
already in that ASCB will see the work. Work that arrives while a CPU is in the
dispatcher for that ASCB can therefore be lost. `[inferred]` from the source,
the dumps and the logs.

The LSMQ is tested only at DS04, at SRB return and in the rescan out of the
wait (DS08B2). DS08B2 needs `LCCADSRW`, which DS05C sets only when going to
wait. `[source: IEAVEDS0, as read in the note]`

## A — the local lock handed to a suspended SRB

The main shape. See `MVS-SUP-0021`.

## B — a POSTed TCB is never dispatched

State: lock free, no SRB queued, NIP's TCB ready (`RBWCF` 0), `ASCBTCBS` 1,
`ASCBCPUS` 0, both CPUs waiting. `[tested]`

Logged order: the NIP task WAITs on one CPU; the other CPU POSTs it under the
master's local lock; the lock release calls the memory switch, which sends no
SIGP (the `ZA18849` shortcut in two stalls, no candidate CPU in one); after
that each CPU's last look at the master ASCB misses the task (TCB active on the
other CPU, or lock held); the CPU leaving DS092 sees `PSAANEW = PSAAOLD` and
waits. `[tested]` Whether the dispatcher's "lock held" skip at DS0551 takes
part was not logged.

## C — an SRB with CPU affinity left on the local SPL

State: all master TCBs waiting, lock free, one SRB on the master's local SPL
(`ASCBSPL`, ASCB+X'1C') with `SRBCPAFF` X'8000' (CPU 0 only); it is NIP's SRB
that is to POST NIP's ECB. One stall. `[tested]`

CPU 1 moved it from the LSMQ to the local SPL while CPU 0 held the master's
lock in the task scan; the memory switch took the `ZA18849` shortcut; CPU 1
entered the SRB loop and skipped the SRB; CPU 0 released, saw `PSAANEW =
PSAAOLD` and waited. `[tested]` for the order; that DS0625 skips the SRB for
its affinity is read from the source, not logged.

## Fixes — candidates only

As of the note's date no fix had been assembled, applied or tested, and the
maintainer had deferred the decision whether to change MVS. No APAR for this
is known; MVS/CE's IEAVEDS0 (UZ30139, 07/17/80) and IEAVELK (UZ37599,
07/02/81) match the source read, so MVS/CE has no later fix.
`[source: nucleus eyecatchers]` Whether IBM fixed it later is not known.

- In IEAVEDS0, after the DS092 release and before the wait, test the current
  ASCB again (local SPL, LSMQ, `ASCBTCBS > ASCBCPUS`). `[inferred]` to cover
  A, B and C; for A see the affinity limit in `MVS-SUP-0021`.
- In IEAVEMS0, take the `ZA18849` shortcut only when the target CPU is not in
  its dispatcher for that ASCB (B and C). `[inferred]`

## Not to confuse with

- A job hanging in a long I/O wait soon after IPL, on one or two CPUs: an SRM
  swap-out, `MVS-SUP-0024`.
- Wait state `064-09` after the reply to `IEA101A`: a different NIP window,
  `MVS-SUP-0022`.
- A separate two-CPU stall of MVS/CE on Hercules (CP01 stuck after the SIGP
  restart, or CP01 in disabled wait 064 while CP00 spins; 2 of 24 starts, 0 of
  24 with one CPU) is recorded in `mvslovers/mvs-docker`'s `mvsce/Dockerfile`.
  Its cause is not known.
