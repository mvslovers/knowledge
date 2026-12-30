# MVS 3.8j: a WTO issued after a failed GETMAIN can itself end the step with S80A or S40D

Measured 2026-12-30 on MVS/CE in throwaway containers. The abend was not seen on TK5 (see "Limits").

When a program has filled the private area and a conditional GETMAIN fails, a WTO that reports the failure can abend the step. It does not always do so: it depends on a few KB.

## Measurement

The program is BREXX/370, a problem program that takes storage until a request is refused. libc370's `malloc()` writes `Out of memory, bytes needed=...` by WTO, then a save area trace, and only then returns NULL. The build with the fix takes the same blocks with a bare conditional GETMAIN and writes nothing; it then reports its own error 60 (or 61).

A test that exhausts the storage, run as five steps of one job of 240 steps (around step 130):

| Build | S80A | Clean end with error 60 |
|---|---|---|
| with the WTO | 3 of 5 | 2 of 5 |
| without the WTO | 0 of 5 | 5 of 5 |

In the three S80A steps the `Out of memory` line is missing from the job log; in the two others it is there.

A second test, around step 75 of a job of about 240 steps:

- With the WTO it ended S80A in one build. In another build it ended **S40D, and the initiator was drained** (seen in one run).
- Without the WTO it ended with error 61, in jobs of 237, 238 and 239 steps.

Where the abend happens: a diagnostic build printed the RB level from the SDWA. The PSW there stands right behind the `SVC 35` of the WTO; the abend itself is taken in the nucleus.

## The system's part of the private area grows with the number of steps

`SYS` value of `IEF374I` in jobs made of BREXX/370 test steps:

| Job | System | First step | Highest | Average growth per step run |
|---|---|---|---|---|
| 4 steps | MVS/CE | 240 KB | 240 KB | - |
| 239 steps | MVS/CE | 1144 KB | 1700 KB | 2.2 KB |
| 239 steps | TK5 | 1156 KB | 1636 KB | 1.8 KB |

Two effects add up. The length of the job counts from its first step on (about 900 KB more for 235 more steps, just under 4 KB per step), and each step that has run adds about 2 KB. One step added in front of a program therefore costs it about 6 KB: with 16 steps added, the value of one and the same later step went from 1552 to 1648 KB (MVS/CE).

So a program in a long job has less storage than the same program in a job of its own, and a test that runs at the storage limit can change its result when steps are added to the job.

## Limits

- The window is small. With an older libc370 (2.28.0 instead of 2.30.5) the build with the WTO also ended cleanly 5 of 5 times.
- TK5: the second test did not abend there, also not in 79 repeated steps behind padding steps. The five-step comparison was not made on TK5.
- S40D and the drained initiator: one run.

Not determined: which GETMAIN in the WTO path fails, and for which subpool. That the WTO needs storage of the system's own (LSQA/SWA) is the explanation that fits the measurements; it was not read in the source of SVC 35. Also open: what decides between S80A and S40D.

## Consequence

An error path after a failed GETMAIN should not write to the console. Return the error first, give a reserve back, and report after that. With libc370, `malloc()` writes the WTO itself; `__getm()` returns NULL silently.

Related: ECO-0012 (libc370's `getmain()` also writes a WTO on every failed request).

Source: mvslovers/brexx370 issue #804, PR #816 (fix) and PR #820 (a test check for the message).
