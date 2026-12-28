---
id: MVS-JCL-0006
title: Two tasks of one address space can both allocate one temporary data set name on VIO — when one frees its DD, the other's next OPEN abends S213-04
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/httplua#58, comment with the cause (issuecomment-8109096364), MVS/CE test system"
  - "mvslovers/libc370#942 and PR #943: the same mechanism, red/green on a throwaway MVS/CE container with 2 CPUs"
  - "The trace below is from the inbox note; the traced test build is not in a repository"
verified_on: 2026-12-27
applies_to: [httplua, httpd, libc370]
tags: [svc99, dynalloc, temporary-data-set, vio, s213, iec143i, 213-04, tmpnam, tmpfile, multitasking]
related: [MVS-JCL-0003, ECO-0048]
---

## The claims

1. Two tasks of one job step each allocate `&&TMP00001` in the same second (SVC 99,
   `DISP=NEW`, VIO). **Both get return code 0 and the same data set name**
   (**MVS-JCL-0003**). `[tested]`
2. One task frees its DD.
3. **The next `OPEN` of the other task's DD fails**: `IEC143I 213-04,IFG0195G`, abend
   S213. `[tested]`

The allocation does not report the collision. The failure shows up later, in the task
that did nothing wrong.

## Trace (shortened)

`T195635.TMP` stands for `SYS26360.T195635.RA000.HTTPLT.TMP00001`, `t=` is the TCB.

```
19.56.35 allocate t=9BA5B8 rc=0 dd=SYS00464 unit=VIO &&TMP00001 -> T195635.TMP   (A)
19.56.35 allocate t=9BAC18 rc=0 dd=SYS00466 unit=VIO &&TMP00001 -> T195635.TMP   (B)
19.56.35 B opens its data set
19.56.35 B frees SYS00466, rc=0
19.56.35 A has opened its data set
19.56.36 A reopens to read
19.56.36 IEC143I 213-04,IFG0195G,HTTPLT,A,SYS00464,VIO
19.56.36 ABEND S213 TCB=009BA5B8
```

In all 9 abends of the traced run another task had freed a DD with the same data set
name before the failing `OPEN` (4 at the first `OPEN`, 5 at the reopen).

## What to do

A program that builds temporary data set names itself needs a part that differs per
task **and** per call. With such names: 400 of 400 requests correct on one server, 200
of 200 on four. `[tested]` The C library's `tmpnam()` did not have such a part before
libc370 2.30.2 (**ECO-0048**).

## Not measured

- TK5, one CPU, a unit other than VIO.
- Why **MVS-JCL-0004** sees error `4704` for a second allocation and here both return
  0: that test named a DASD volume, this one uses VIO. The difference was not examined.
- Why the `OPEN` finds no data set was not traced in system code, and `213-04` was not
  checked against a manual.
