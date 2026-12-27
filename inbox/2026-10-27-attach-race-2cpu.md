# 2026-10-27 — ATTACH on a second CPU: the subtask can finish before ATTACH's caller has stored its results (measured)

Source: libc370#465, PR #735 (fix commit c4154c7, merged as 8bde89c on libc370 main),
and an independent acceptance test.
Code: `src/mvs/thread/@@ctcrtx.c` (`cthread_create_ex()`, `attach()`) and
`src/mvs/thread/@@cthrd.asm` (`CTHREAD`, the subtask driver), as of libc370 2.27.0.

Platform: MVS 3.8j. All runs in **throwaway MVS/CE containers with 2 CPUs** (Hercules
started CP00 and CP01, `NUMCPU 2` in `local.cnf`), started for the run and removed
after it. These are container results, not results of a long-lived system.

## 1. Finding

`ATTACH` starts the new task at once. With a second CPU the subtask can be dispatched,
run and end **before the attaching task has executed the instructions after the SVC**
(storing R1 = new TCB address and R15 = return code). Two consequences, both seen:

1. **A field written by both sides is not safe.** `attach()` stored R15 into
   `task->rc`, which is also the field the subtask driver (`CTHREAD`, label `CTHDRC`)
   stores the thread function's return code into. The owner then read `task->rc` back
   as "the ATTACH return code". A thread that had already returned nonzero looked like
   a failed ATTACH; the cleanup freed the handle (control block, stack, termination ECB)
   under a subtask that was still ending. MVS then posted the freed ECB at subtask end:
   **ABEND S43E** (invalid ATTACH ECB) on the owner; other runs ended SA03, S0C4, S000
   U0001 or returned a wrong value from `cthread_wait()`.
2. **A field the attacher sets after ATTACH is not there yet.** `task->tcb` is stored by
   the owner after ATTACH returns. A thread function that asked `cthread_self()` first
   thing found no handle and got `NULL`.

Fix: ATTACH's R15 goes into its own local variable, never into a field the subtask
writes; the subtask driver stores its own TCB address (`PSATOLD`) in the handle before
it calls the function. The owner stores the same value later, harmless.

Rule of thumb: anything the new task reads or writes must be valid **before** ATTACH,
or be written by the new task itself. The attaching task owns nothing after the SVC
that the subtask may also touch.

## 2. A one-CPU container cannot show this

On one CPU the subtask runs only when the owner gives up the CPU (it waits), so the
sequence cannot interleave. About 510 runs of `tstctwd` on a one-CPU container (the
`mvsce-target` image default) showed nothing; on 2 CPUs the unfixed library fails
reproducibly (section 3).
A green run on a one-CPU container says nothing about this class of race. Check
`NUMCPU` in `/MVSCE/conf/local.cnf` before trusting a green result. (At the time of
writing `mvsce-target` did not pass `MVSCE_NUMCPU` on to the container; tracked as
mvs-docker#34. The container had to be started with `docker run -e MVSCE_NUMCPU=2`.)

## 3. Measurements

Original report: one ABEND S43E in 26 runs of `tstctwd` (create, `cthread_wait()`,
`cthread_delete()`), on a long-lived system.

Reproduction and fix check, 2-CPU containers:

| Test | Library | Result |
|---|---|---|
| `tstct465` (new: create a thread that returns at once, check handle, rc, ECB, `cthread_self()`) | before the fix | 3 steps: S43E, SA03, S43E; first step `create failed: 4, thread rc wrong: 2, ECB code wrong: 3, handle kept: 3`; log line `cthread_delete(...): TCB(...) has not ended, task and stack retained` |
| `tstct465` | after the fix | 2900 rounds (3 steps x 300, 2 steps x 1000), every step CC 0000, all counters 0 |
| `tstctwd`, 2 jobs x 60 steps run at the same time (120 runs) | before the fix | 9 of 120 wrong: 2 x S43E, 4 x SA03, 1 x S000 U0001, others |
| `tstctwd`, same load, same container | after the fix | 0 of 120 (JOB00038, JOB00039: CC 0000, 120 x "4/4 passed") |
| `tstctwd`, 3 jobs x 120 steps at the same time (360 runs, author's run) | after the fix | no ABEND, no "has not ended" |

The independent acceptance test ran the same tests in its own 2-CPU container and got
the same picture: failures without the fix, none in 3020 rounds and runs with it. The red control (`TSTC465R`) is the same test linked against a `libc.a`
built from the commit before the fix, run as its own job.

## 4. Open

- Not measured on a real system with two CPUs; MVS 3.8j on Hercules with `NUMCPU 2`
  is the only platform tried.
- No dump of an S43E was read. The cause is inferred from the code and from the fix
  removing the symptom, with the red/green control as the evidence.
