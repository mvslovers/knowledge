---
id: MVS-SUP-0013
title: With a second CPU an ATTACHed subtask can end before its creator has stored ATTACH's results — a one-CPU system never shows it
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#465 and PR mvslovers/libc370#735 (merged as 8bde89c, released in 2.27.0): cause and reproduction, throwaway MVS/CE containers with 2 CPUs"
  - "libc370 test/mvs/tstct465.c; src/mvs/thread/@@ctcrtx.c and @@cthrd.asm"
  - "IEAVEED0 (MVS 3.8j DETACH), ABEND43E EQU X'43E' 'code for mother, invalid ATTACH ECB', as quoted in libc370#465"
  - "mvslovers/mvs-docker README (main) on the CPU count of the images; mvs-docker#34 (closed 2026-10-27)"
  - "The run counts of the independent acceptance test are from the inbox note"
verified_on: 2026-10-27
applies_to: [libc370, mvs-docker]
tags: [attach, detach, subtask, ecb, tcb, multiprocessor, 2-cpu, race, numcpu, s43e, sa03, testing]
related: [ECO-0041, MVS-SUP-0011]
---

## The claims

1. **`ATTACH` starts the new task at once.** With a second CPU the subtask can be
   dispatched, run and end before the attaching task has executed the instructions
   after the SVC, those that store R1 (new TCB address) and R15 (return code).
   `[tested]`
2. **On one CPU this sequence cannot happen** as long as the subtask only gets the CPU
   when the attaching task waits, so a one-CPU test says nothing about this class of
   race. About 510 runs of the failing test on one CPU showed nothing; on two CPUs the
   same library fails reproducibly. `[tested]` (that one CPU can never interleave here
   is `[inferred]`)

## Rules

- Whatever the new task reads or writes must be valid **before** `ATTACH`, or be
  written by the new task itself (its own TCB address is at `PSATOLD`).
- Never keep `ATTACH`'s return code in a field the subtask also writes.
- Before you trust a green run, check `NUMCPU` in the Hercules configuration. The
  `mvsce-target` image of mvs-docker runs one CPU by default; `MVSCE_NUMCPU=2` gives
  two. The tk5 image keeps one CPU. `[source: mvs-docker README]`

## Evidence

What the unfixed C library did on two CPUs (the defect is **ECO-0041**):

| Test | Library | Result |
|---|---|---|
| `tstct465`, thread that returns at once | before the fix | S43E, SA03, S43E in three steps |
| `tstct465` | fixed | 2,900 rounds, every step CC 0000 |
| `tstctwd`, 2 jobs x 60 steps at once | before the fix | 9 of 120 wrong (2 x S43E, 4 x SA03, 1 x U0001, others) |
| `tstctwd`, same load | fixed | 0 of 120 |
| `tstctwd`, 3 jobs x 120 steps at once | fixed | 360 runs, no abend |

## Not measured

- A real machine with two CPUs. Hercules with `NUMCPU 2` is the only platform tried.
- No dump of an S43E was read. The cause is inferred from the code and from the
  red/green control. `[inferred]`
