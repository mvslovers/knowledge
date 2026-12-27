# JES2 4.1: the class of a job on the execution queue is in JQETYPE, not (only) in the JCT

Date: 2026-11-10. Measured on a long-lived MVS 3.8j test system (JES2 4.1) with the held test job ZSIN (JOB02886) of the project `sdsf`; put back to class A afterwards.

## Finding

For a job on the execution queue (`JQETYPE & X'C0'` = `X'40'`, `_XEQ`), the low bits of `JQETYPE` are its class: **`JQETYPE` is the EBCDIC character of the class less X'80'**, i.e. the class is `JQETYPE | X'80'`.

`$TJnnnn,C=x` changes only this byte. `JCTCLASS` in the job's JCT keeps the class the job was read in with. A program that shows the class from the JCT shows the old one after a `$T ... C=`.

Consequences:

- The bits below X'40' of an execution-queue `JQETYPE` are **not** queue flags. Class A is X'41', which has the `_HARDCPY` bit (X'01') set, class B X'42' the `_OUTPUT` bit (X'02'). Code that tests `JQETYPE & (_OUTPUT | _HARDCPY)` to find jobs on the print queue must first exclude `_XEQ`, or it takes waiting jobs of many classes for printable ones (a bug found this way in sdsf's O panel).
- Started tasks and TSO users sit on the execution queue too, with X'50' and X'60' (the characters `}` and `\` with X'80' added): not letters, so not mistaken for a class.

## Measurement

ST with a debug build showing raw `JQETYPE`, the class set from the SDSF command line with `/$TJ2886,C=x` and confirmed with `$DJ2886` (`AWAITING EXECUTION x`):

| Class | A | B | I | J | P | R | S | Z | 0 | 9 | STC | TSU |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| JQETYPE | 41 | 42 | 49 | 51 | 57 | 59 | 62 | 69 | 70 | 79 | 50 | 60 |

A first guess (an index 1-36 of A-Z, 0-9) matched A and B only; J showed as Q, Z as A.

## Source

sdsf commits 514bb4f (first, wrong guess), 247ca51 (the measured encoding, the O fix). The JQE mapping: `include/ibm/jes2/jqe.h` (`QUECLASS 0x7F`, "class of job queued for execution").
