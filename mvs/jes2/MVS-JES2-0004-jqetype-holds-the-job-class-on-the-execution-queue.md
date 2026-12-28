---
id: MVS-JES2-0004
title: JES2 4.1 — on the execution queue JQETYPE holds the job class, and $T changes it there while JCTCLASS keeps the old one
status: tested
platform: [mvs38j]
sources:
  - "Measurement of 2026-11-10 on a long-lived MVS 3.8j test system with JES2 4.1 (held job ZSIN, JOB02886; class set with `$TJ2886,C=x`, confirmed with `$DJ2886`, raw JQETYPE shown by a debug build), recorded in the capture note of that date; the debug build was not kept"
  - "mvslovers/libc370 include/ibm/jes2/jqe.h (JQETYPE: QUECLASS X'7F' 'class of job queued for execution', _XEQ, _OUTPUT, _HARDCPY, _FREE)"
  - "mvslovers/sdsf (commit fbe3868), src/isfst.c job_class (the encoding, with the comment naming A, J, S, Z, 0 and 9 as measured) and fill (queue bits tested only without _XEQ)"
verified_on: 2026-11-10
applies_to: [sdsf, libc370, mvsmf, ftpd]
tags: [jes2, jqe, jqetype, job-class, jctclass, execution-queue, checkpoint, $t]
related: [MVS-JES2-0003, MVS-JES2-0005]
---

## The claim

For a job on the execution queue (`JQETYPE & X'C0'` = `X'40'`), **`JQETYPE` is the
EBCDIC character of the job class less X'80'**: the class is `JQETYPE | X'80'`. `[tested]`

`$TJnnnn,C=x` changes this byte. `JCTCLASS` in the job's JCT keeps the class the job
was read in with. A program that takes the class from the JCT shows the old class after
a `$T ... C=`. `[tested]`

## The measurement

| Class | A | B | I | J | P | R | S | Z | 0 | 9 | STC | TSU |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JQETYPE (hex) | 41 | 42 | 49 | 51 | 57 | 59 | 62 | 69 | 70 | 79 | 50 | 60 |

The value is the character code, not an index of the classes: an index 1 to 36 of A-Z,
0-9 matches A and B only (J showed as Q, Z as A).

## Consequences

- **The bits below X'40' of an execution-queue `JQETYPE` are not queue flags.** Class A
  is X'41', which contains the `_HARDCPY` bit (X'01'); class B is X'42', which contains
  `_OUTPUT` (X'02'). A test `JQETYPE & (_OUTPUT | _HARDCPY)` for "on the print queue"
  must first exclude `_XEQ`, or waiting jobs of many classes count as printable. sdsf had
  this bug on its output panel. `[tested]`
- `X'FF'` (free element) also has the `_XEQ` bit. Test `X'C0'`, not only X'40'.
- Started tasks and TSO users are on the execution queue too, with X'50' and X'60'. With
  X'80' added these are `}` and `\`, not letters. `[tested]`
- Consumers of libc370's `JESJOB.q_type` see the same byte. mvsMF (commit 26e0df0,
  src/jobsapi.c) and FTPD (commit 965ff43, src/ftpd#jes.c) decide whether to report a
  return code with `q_type & (_OUTPUT | _HARDCPY)` alone; by the encoding above that is
  also true for a job waiting in class A. Their status text tests `_XEQ` first. What a
  client is shown for such a job was not tested. `[inferred]`
