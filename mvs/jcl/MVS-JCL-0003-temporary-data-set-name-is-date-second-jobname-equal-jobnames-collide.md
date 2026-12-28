---
id: MVS-JCL-0003
title: The name of a temporary data set from SVC 99 is built from date, second and job name — address spaces with one job name collide with error 0210
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/httplua#49, comment with the cause (issuecomment-8104910867): names returned, run table, throwaway MVS/CE container with 2 CPUs, HTTPD 63db0c3, HTTPLUA 5b7283e, UFSD 2.0.0-rc1"
  - "mvslovers/httplua PR #57 (merged as ae40a7d): the unique-name fix and its measurement"
  - "The returned-name lines of the single requests are from the inbox note of the same diagnosis"
verified_on: 2026-12-26
applies_to: [httplua, httpd, libc370]
tags: [svc99, dynalloc, temporary-data-set, daldsnam, dalrtdsn, dsname, 0210, job-name, multiple-servers]
related: [MVS-JCL-0004, MVS-JCL-0005, MVS-JCL-0006, ECO-0014, ECO-0048]
---

## The claims

1. **A dynamic allocation with `DALDSNAM` = `&name` and `DISP=NEW` gets the data set
   name `SYSyyddd.Thhmmss.RA000.<jobname>.<name>`.** Without `DALDSNAM` the name ends
   in `...RA000.<jobname>.R<nnnnnnn>`. `[tested]`
2. **Two address spaces with the same job name that allocate the same `&name` in the
   same second ask for the same data set, and the second is refused**: SVC 99 return
   code 4, error `0210`. `[tested]`
3. **Leaving the name out does not avoid it.** The `R<nnnnnnn>` number is not unique
   across address spaces; it looks like a counter per address space (that reading is
   `[inferred]`). `[tested]`
4. The first request need not still be running. `[tested]`

The meaning of `0210` was not checked against a manual; the issue reads it as "data set
held by another job". `[inferred]`

## Evidence

```
SVC99 OK STDOUT    dsn=SYS26360.T162645.RA000.HTTPLT.STDOUT      server A
SVC99 FAIL STDOUT  rc=4 error=0210 info=0000                     server B, same second
SVC99 OK STDOUT    dsn=SYS26360.T171708.RA000.HTTPLT.R0000165    no DALDSNAM
```

Web servers from one procedure, each request allocating `&STDOUT` and `&STDERR`:

| Module | Servers | Job names | Requests | No answer |
|---|---|---|---|---|
| unchanged | 4 | same | 100 | 44 |
| unchanged | 4 | four different | 100 | 0 |
| with messages | 4 | same | 80 | 38 (38 times `0210`) |
| with messages | 4 | four different | 200 | 0 |
| name carries the ASID | 4 | same | 200 | 0 |
| no `DALDSNAM` | 4 | same | 100 | 36 (36 times `0210`) |

With two servers of one job name, 200 requests to one of them alone did not fail; with
one request to the second server right before each, 12 of 20 failed.

## What to do

Put into `<name>` something that differs between all requests that can run at once.
HTTPLUA's fix packs the stream, the ASID and the TCB address into the 8 characters
(merged in PR #57; 200 of 200 requests correct with four servers). The ASID alone
covers address spaces only, not two tasks of one (**MVS-JCL-0006**). No HTTPLUA release
contained the fix at the time of ingest.

## Not measured

TK5 or a system with one CPU; a batch job with the same job name as a server; another
value of the `.RA000` qualifier.
