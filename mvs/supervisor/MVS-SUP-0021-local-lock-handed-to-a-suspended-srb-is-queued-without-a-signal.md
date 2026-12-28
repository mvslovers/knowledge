---
id: MVS-SUP-0021
title: The dispatcher's release of the local lock hands it to a suspended SRB and queues the SRB without signalling any CPU — both CPUs can then wait
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-12: dumps and PC-hit log of MVS/CE 3.0.0 on Ferrite"
  - "Inbox note 2026-12-17, part B: the same window on MVS/CE 4.1.2"
  - "Ferrite's internal tracker, as cited by the notes"
  - "Dave Kreiss' MVSBLD source (IEAVEDS0, IEAVELK) and AMACLIB SCHEDULE, as cited by the note"
verified_on: 2026-12-17
applies_to: [mvsce]
tags: [multiprocessing, mp, local-lock, ssrb, lsmq, cvtlsmq, schedule, ieavelk, ieaveds0, lost-wakeup, ascblock, suspend-id]
related: [MVS-SUP-0020, MVS-SUP-0023]
---

## The state at the stall

- Master ASCB (`01C178`, ASID 1): `ASCBLOCK = 7FFFFFFF`. That is the
  **suspend id**: the local lock is owned by a suspended SRB (SSRB), not by a
  CPU and not by an interrupted local supervisor (`DSINTPID`).
  `[source: IEAVELK SUSPNDID]`
- The SSRB is on the local service manager queue (`CVTLSMQ`, at `01D658`).
- No ready TCB, GSMQ empty, DISP lock free, both CPUs in the wait ASCB.
  `[tested]` (all 24 stalls of the logged series)

## The path

| Step | CPU | Where | What |
|---|---|---|---|
| 1 | idle | DS04, DSRT0173 | tests the LSMQ, finds it empty, goes to wait |
| 2 | releasing | DS09 | holds the master's local lock, scans the TCBs, none ready |
| 3 | releasing | DS092 | `CDS` on `ASCBLOCK` + `ASCBLSQH` fails: the suspend queue is not empty |
| 4 | releasing | IEAVELK `LRELDISP` → `LLRELSRB`/`LLRSPNID` | dequeues the SSRB, stores the suspend id, `SCHEDULE`s the SRB onto the LSMQ |
| 5 | releasing | DS093 | `PSAANEW = PSAAOLD`, goes on below the current ASCB and waits without testing the LSMQ again |

`[tested]` (PC-hit log: in 21 of 24 logged stalls the push comes after both
CPUs' last LSMQ test; the other 3 lie within one instruction of it.)

Why nobody is woken `[source]`:

- The hand-over branch of IEAVELK does not call the memory switch. `LLRELMS` is
  reached only when the lock is freed (suspend queue empty).
- `SCHEDULE` is a `CS` loop that pushes the SRB onto `CVTLSMQ` or `CVTGSMQ`.
  It signals nobody. The automatic wake for scheduled SRBs (`WAKEUP` in
  IEAVESC1) serves global SRBs only.
- The dispatcher tests the LSMQ at DS04, at SRB return, and in the rescan out
  of the wait (DS08B2). None lies between step 4 and the wait.

An earlier memory switch does not decide it: the last IEAVEMS0 call before the
stall had sent its SIGP in 4 of 6 logged stalls and taken the `ZA18849`
shortcut in 2. `[tested]`

## Who the SRB is

In the dumps it is NIP's own task, suspended: `SRBASCB` = master, `SRBPTCB` =
`0001C360` (NIP's TCB), saved PSW `070C0000 001E172A`, right after NIP's
`SETLOCK OBTAIN,TYPE=LOCAL,MODE=UNCOND` in IEAVNIPM. The resume routine
`SRBRMTR` was `00054780` (IEAVEPCR's IEAVEFRE) on MVS/CE 3.0.0. `[tested]`

On MVS/CE 4.1.2 the same window was decoded at the local-lock release
(`00DB5A`/`00DC46`): the SSRB it schedules **may run only on CPU 0**. `[tested]`
(inbox note 2026-12-17) Status at that date: understood, not fixed.

## Fix candidates — analysis only, untested as of the notes' dates

- **(a)** In IEAVELK, after the `SCHEDULE` in LLRELSRB, go to the memory-switch
  part of LLRELMS, entering *after* its four `ST R0/R1/R14/R15,PSALKR*`
  (LLRELMS+X'10'), or the caller's saved registers are overwritten. It helps
  only when the other CPU is the one the switch picks.
- **(b)** In IEAVEDS0 after the release in DS092, force one rescan before the
  wait (set `LCCADSRW`, or test GSMQ and LSMQ). There is no room in place, so
  it needs a branch to a patch area.

The note says (b) fixes this shape for the releasing CPU whatever the other one
does. With the affinity above, a releasing CPU other than CPU 0
cannot run the SSRB itself; whether a rescan then leads to a signal for CPU 0
has not been analysed. `[assumed]`

Both are ZAPs to nucleus modules (a usermod and an IPL).
