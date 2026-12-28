---
id: MVS-LNK-0012
title: The 32768th LOAD of one module without a DELETE fails with completion code 906
status: tested
platform: [mvs38j]
sources:
  - "Measured 2026-12-26 in a throwaway MVS/CE container (one CPU), batch job IRXLEAK4, container-local JOB00044, REGION=8M: inbox note; program and job output are not in a repository"
  - "mvslovers/httprexx#34, comment of 2026-12-26, and mvslovers/rekx370#340 (the same result: the 32768th LOAD of IRXANCHR, S906)"
  - "libc370 v2.6.1 src/mvs/link/@@load.c: BLDL plus LOAD DE=,DCB=,ERRET="
verified_on: 2026-12-26
applies_to: [libc370, rexx370, httprexx, httpd]
tags: [load, delete, 906, s906, use-count, iea703i, erret, long-running, server]
related: [MVS-LNK-0004, MVS-LNK-0005]
---

## The claim

One task that issues `LOAD` for the same module again and again and never issues
`DELETE` gets 32,767 LOADs. **Number 32,768 fails with completion code 906.** `[tested]`

With `ERRET=` on the LOAD the step does not abend: the program gets no entry point, and
the 906 is visible only in the console message.

## Evidence

```
10.11.19 JOB   44  $HASP373 IRXLEAK4 STARTED - INIT  1 - CLASS A - SYS MVSC
10.11.51 JOB   44  IEA703I 906    IRXLEAK4 S1       MODULE ACCESSED IRXANCHR
...
28672 LOADs without DELETE done
LOAD number 32768 failed
```

The loop called libc370's `__load(NULL, "IRXANCHR", ...)` (cc370 1.4.0, libc370 2.6.1).
The module was a data module linked REUS and not RENT, found through STEPLIB.

## What follows

A long-running program that loads a module per request and never deletes it stops being
able to load it after 32,767 LOADs. Every LOAD needs its DELETE, or the module is loaded
once and kept (**MVS-LNK-0005**). Adding a DELETE alone can be wrong: if nothing else
holds the module, a table that lives in it disappears with it (rekx370#340). REKX/370
fixed its case in `be876ed`; it had no release at the time of ingest.

## Not measured

- Whether the limit holds per task or per address space (one task was loading).
- Which counter runs out. 32,767 is the largest signed halfword, which suggests a
  halfword count; no control block was looked at. `[inferred]`
- A RENT module, `LOAD EP=`, a module from the link list or LPA.
- `LOAD` without `ERRET=`.
- TK5.
