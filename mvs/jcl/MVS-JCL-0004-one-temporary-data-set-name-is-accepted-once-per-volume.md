---
id: MVS-JCL-0004
title: Within one job a temporary data set name is accepted only once per volume — error 4704, and without a volume each further one goes to another volume
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/httplua#49, comment with the cause (issuecomment-8104910867): batch test program with __svc99(), throwaway MVS/CE container with 2 CPUs"
  - "The request parameters are from the inbox note; the test program is not in a repository"
verified_on: 2026-12-26
applies_to: [httplua, libc370]
tags: [svc99, dynalloc, temporary-data-set, 4704, ief238d, 0484, volume, vs, sysda]
related: [MVS-JCL-0003, MVS-JCL-0005]
---

## The claims

One job allocates the same `&name` several times within one second, without freeing:

| Case | Result |
|---|---|
| two allocations naming the same volume | first succeeds, second fails with error `4704` |
| no volume named | each goes to a different volume and reads back its own content; 16 volumes were used |
| the 17th without a volume | `IEF238D ... REPLY DEVICE NAME OR 'CANCEL'`, the program waits; after `CANCEL` error `0484` |

`[tested]`

The request: ddname returned, `DALDSNAM` `&STDOUT`, new, block size 27998, LRECL 255,
VB, PS, space 1,1 tracks, `DALRTDSN`, `DALRTVOL`, `S99VRBAL`, `S99NOCNV`.

## What follows

A server that allocates one fixed name per request can have only as many such data sets
open in one second as the system has volumes for temporary data sets. Under HTTPD up to
8 allocations of one name within a second were accepted, and no failure was seen with a
single server. `[tested]` The limit itself was not run under HTTPD.

A name that differs per request avoids the question (**MVS-JCL-0003**): distinct names
do share a volume. `[tested]` (httplua PR #57)

## Scope

- DASD data sets. On VIO two allocations of one name both returned 0
  (**MVS-JCL-0006**).
- The meaning of `4704` and `0484` was not checked against a manual.
