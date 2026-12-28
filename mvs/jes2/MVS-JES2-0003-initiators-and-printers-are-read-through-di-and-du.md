---
id: MVS-JES2-0003
title: JES2 4.1 — a program reads initiators and printers only by issuing $DI and $DU,PRTS and parsing the answer from the master trace table
status: tested
platform: [mvs38j]
sources:
  - "Measurement of 2026-11-09 on a long-lived MVS 3.8j test system with JES2 4.1 (log probe and `$DI1` issued on the console), recorded in the capture note of that date; the raw log was not kept"
  - "mvslovers/sdsf (commit fbe3868), src/isfpan.c (ask_jes2, log_text, read_init, printer_row, read_pr), src/isfst.c (op_command, log_load), test/tso/inits.lua and test/tso/pr.lua"
  - "mvslovers/sdsf issue #48 (active printer, throwaway MVS/CE) and #72 (HALTING / DRAINING initiator, throwaway MVS/CE): public issue texts, not re-run at ingest"
verified_on: 2026-11-09
applies_to: [sdsf]
tags: [jes2, initiator, printer, pit, dct, $di, $du, hasp000, master-trace-table, svc34]
related: [MVS-JES2-0004]
---

## The claim

The JES2 checkpoint that a program reads with libc370's `jesopen()` holds job queue
elements, the JOT and JOEs, but **neither initiators nor printers**. JES2 keeps them in
its own address space, and MVS 3.8j has no cross-memory services to read it. The only
way found is to issue the display command and read JES2's answer from the master
trace table. `[tested]` for the commands and answers; "not in the checkpoint" and "only
way" are the project's analysis, not read from JES2 source here. `[inferred]`

| Wanted | Command |
|---|---|
| initiators | `$DI` |
| local printers | `$DU,PRTS` |

## How to read the answer

- Issue the command with SVC 34. That needs an authorized caller (sdsf switches to
  key 0 around the SVC). Without the authority nothing is returned.
- The answer is not in the table at once: it takes some 100 ms. sdsf re-reads the
  table every 100 ms for at most about 3 s. `[source: isfpan.c ask_jes2]` A
  "NO ANSWER FROM JES2" was seen once right after a job submit
  `[source: sdsf internals/pitfalls.md]`.
- **Older answers are still in the table.** Count the echoes of your own command before
  and after issuing it, and take the `$HASP000` lines after the last echo.
- The message text starts after 24 columns of flags, time and job.
- Every display leaves the command and its answer in the system log (sdsf#46).

## $DI

```
0000 17.00.21 STC 1162  $DI
8000 17.00.21           $HASP000    INIT  1 INACTIVE ******** C=A
8000 17.00.21           $HASP000    INIT  4 DRAINED  ******** C=DCBA
```

- An **active initiator names the job by type and number, not by name**:
  `$HASP000    INIT  1 ACTIVE   JOB 2736 C=A` (job ZSWA, JOB02736, waiting for a reply).
  `[tested]` Job name, step and ASID have to be joined from the JES2 queue and the
  address-space chain.
- After `$ZIn` or `$PIn` on an initiator that runs a job, the status is `HALTING` or
  `DRAINING` and the job is still named: `INIT  1 HALTING  JOB   50 C=A`. Reported in
  sdsf#72, not re-run.

## $DU,PRTS

Two lines per printer. The second is indented under the first and has no printer name.
A value can have blanks before its comma (`C=6   ,STD`). `[tested]`

```
$HASP000 PRINTER1  00E INACTIVE F=STD1,OPER P=N R=LOCAL    C=6   ,STD
$HASP000                        T=0   ,STD S=Y LIM=0-* Q=A
$HASP000 PRINTER3  015 DRAINED  F=STD1,AUTOM P=N R=LOCAL    C=6   ,STD
$HASP000                        T=0   ,STD S=Y LIM=0-* Q=AJ
```

- Take the next `$HASP000` line as a printer's second line **only if it is indented**.
  Another console's answer can stand between them and would otherwise be merged into
  the printer before it. `[source: isfpan.c read_pr]`
- **An active printer names its job in parentheses, with the job name**:
  `PRINTER1  00E ACTIVE   (JOB    45 ZBIG) F=STD1,`. Reported in sdsf#48, not re-run.
  The fourth word is `(JOB`, not `JOB` as for an initiator, so a parser that treats the
  two alike finds no job; the same holds for `HALTED` and `DRAINING` (sdsf#48).
- Remote printers are not part of `$DU,PRTS` and were not looked at.
