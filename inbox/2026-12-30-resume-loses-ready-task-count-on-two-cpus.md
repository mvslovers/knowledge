# RESUME can lose a count of ready tasks on two CPUs: a ready task is never dispatched again

Date: 2026-12-30. Platform: MVS 3.8j (MVS/CE under Hercules), two CPUs.
Related: MVS-SUP-0020 to MVS-SUP-0023. This is a different fault from the lost wakeup in MVS-SUP-0020.

## Symptom

One address space with several tasks stops for good, while the rest of MVS still accepts work.

- Both CPUs are in the enabled wait. GSMQ, LSMQ and GSPL are empty and the local lock is free.
- Exactly one TCB in the system is ready, but `ASCBTCBS` of its address space is one too low (0 in the server dumps, -1 in the batch case below). By that count there is nothing to dispatch.
- `D A,L` is executed, but the address space stays stopped. In MVS-SUP-0020 an outside interruption releases the system; here it does not.

Measured in 9 dumps of a multi-task server. In 4 of 4 trials, changing only `ASCBTCBS` from 0 to 1 from the Hercules console made the address space run again at once.

## Mechanism

RESUME is in IEAVETCL, here at level `UZ29328 12/20/79`. The addresses are those of the MVS/CE nucleus in MVS-SUP-0023.

SUSPEND subtracts 1 from `ASCBTCBS` and sets the RB wait count to 1. RESUME sets the wait count back to 0 and adds 1 to `ASCBTCBS`. If the task is still active on the other CPU, RESUME takes a second path:

    04EAC0  CS   RB wait count 1 -> 0       from here on the task may run on
    04EADA  CS   set the intersect at the TCB
              fails (task still active)  -> 04EAFC: RB still the top RB?
                                            04EB10: ASCBTCBS + 1
              works (task has left its CPU) -> back to the common code at 04E9E4
    04E9E4  C    RB still the top RB?
    04E9F0  LTR  TCB+X'20' zero?
    04E9F6  CLI  RB wait count zero?        if not: leave WITHOUT adding 1
    04EA12  CS   ASCBTCBS + 1

Between `04EAC0` and `04E9F6` the task can run on, reach a WAIT or its next SUSPEND, and give up its CPU. RESUME then finds a wait count of 1 again and does not add. The WAIT or SUSPEND has already subtracted its own 1, so one count is missing for good.

## Evidence

An instrumented emulator logged every successful `CS` on `ASCBTCBS` and on the RB wait count in SUSPEND and RESUME. MVS itself was not changed. One loss:

    763384  cpu1  SUSPEND  ASCBTCBS 5->4
    763385  cpu1  SUSPEND  RB wait count 0->1
    763386  cpu0  RESUME   RB wait count 1->0   (second path)
    763387  cpu1  WAIT     ASCBTCBS 4->3        same task
            cpu0           no matching add

All RESUMEs through the second path, by what the task did meanwhile:

| Log | Task did nothing: added | Task did WAIT or SUSPEND: not added |
|---|---|---|
| server, run 1 | 70 | 3 |
| server, run 2 | 13 | 2 |
| batch job, 4 subtasks calling LOCATE | 49 | 5 |

All 10 losses have this pattern, and no counted case has it. The batch job was not authorized and also stopped, so the fault does not depend on the server.

## Not shown

- The failing test at `04E9F6` was not observed itself. It is inferred from the code and the order of the log records.
- The exact path was traced only on the instrumented emulator, which slows the CPUs a little. The server also stopped on the unmodified emulator, with the same final state.
- The batch job did not stop on the unmodified emulator: 3 jobs of 80,000 LOCATEs each ran to the end.
- Presumed, not measured: any address space with several tasks and VSAM I/O (SVC 121 waits with SUSPEND/RESUME) can be hit; host load raises the rate, because the host can preempt a CPU thread inside the window; on real hardware the window is tiny.
- It is not known whether IBM ever shipped a PTF for this.

## Wrong turns

- The lost wakeup of MVS-SUP-0020/0021: the queues are empty and `D A,L` does not help.
- A store into the counter that bypasses `CS`: the logged chain of values has no gap.
- A race of `STATUS STOP/START` or `ENQ SMC=STEP` with WAIT/POST: 20,000 to 400,000 cycles per variant without a loss.

## Avoiding it

Run with one CPU. The second path needs the task to be active on another CPU (inferred from the code). 20 server runs on one CPU did not stop. There is no tested fix.
