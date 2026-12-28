---
id: ECO-0031
title: BREXX/370 NJE38 functions — since 3.0.0 they need SVC 244 (FACILITY SVC244), not an APF-authorized BREXX; earlier builds abend
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/brexx370#328: run of 2026-10-31 (master, libc370 2.8.1, throwaway TK5 container, JOB00051-00057) and the closing run of the 3.0.0 code (JOB00054-00080)"
  - "mvslovers/brexx370 commits 9a3af6b and 4de3d49 (both in v3.0.0); src/rxnje.c at v3.1.3"
  - "mvslovers/brexx370 docs/books/ref/ext-nje.typ at v3.1.3"
verified_on: 2026-11-01
verified_platforms: ["TK5 Update 5"]
applies_to: [brexx370]
tags: [brexx, nje38, njerly, subtask, svc244, apf, s102, s047, sa03, __njeregister, __njereceive, rakf]
related: [ECO-0030]
---

## The claims (3.0.0 and later)

- **The subtask works end to end**: register, receive a message sent by a second job or by
  oneself, deregister. `[tested]`
- **The requirement is READ on the RAKF profile `FACILITY SVC244`.** BREXX stays unauthorized
  and takes authorization around each `NJERLY` call. Without access `__NJEREGISTER` and
  `__NJESEND` return `-5` and write `BRX0010E`, with no abend. `[tested]` `[source: 4de3d49]`
- **`__NJESEND` in a batch step without a TMP returns `-3`.** `[tested]`
- **The NJE38 started task has to be running and `NJERLY` reachable** (link list, or as the
  only `STEPLIB`). `[source: ext-nje.typ]`
- Further requirements and error codes are in the BREXX/370 Reference; they are not
  repeated here.

## What earlier builds did (2026-10-31, before 3.0.0)

With an APF-authorized BREXX: register 0, receive 3 (`#TIMEOUT`) without traffic, receive 1
(`#MSG`) with `_DATA` = `From HERC01: HELLO FROM A SECOND JOB`, deregister 0. `[tested]`

| Defect seen | Now |
|---|---|
| Unauthorized BREXX: S102, S047 or SA03 | SVC 244, `-5` without access (`4de3d49`) |
| `__NJEDEREGISTER` with no prior `__NJERECEIVE`: S102 | no-op (`9a3af6b`) |
| `__NJEDEREGISTER` did not upper-case its argument (28) | upper-cases (`9a3af6b`) |
| Exec ends without deregister: SA03 | the subtask is ended (`4de3d49`) `[source]` |
| Under a TMP: CC 12, subtask S047, NJE38 task later S0C1 | two jobs under `IKJEFT01` work with a freshly started NJE38 `[tested]`; the S0C1 was not reproduced |

A build against libc370 2.8.1 needs no `IDENTIFY CTHREAD` of its own for the subtask.
`[tested]`
