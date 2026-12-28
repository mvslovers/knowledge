---
id: MVS-LNK-0010
title: An AC(1) job step program from an APF-authorized library is fetched into key-0 storage — in key 8 it abends S0C4 when it stores into itself
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/ufsd#64 (closed): three user dumps of UFSD started from an authorized STEPLIB, the dump excerpts and the reading in the issue comments; fixed by PR mvslovers/ufsd#66"
  - "ufsd CLAUDE.md, rule 'No writable statics in an AC(1) module', and tools/check-module-data.py (enforced in CI)"
  - "Throwaway TK5 container, 2026-10-26: UFSD007I AUTHORIZED BY LIBRARY (MODULE KEY 0) after the APF entry and IPL (MVS-SUP-0012)"
verified_on: 2026-10-26
applies_to: [ufsd, httpd, ftpd, libc370]
tags: [apf, ac1, program-fetch, subpool-252, key-0, s0c4, writable-static, reentrant, svc244, jscbauth]
related: [MVS-SUP-0012, MVS-SUP-0002, ECO-0001]
---

## The claim

When an `AC(1)` module is the job step program and comes from an APF-authorized
library, the step is authorized at fetch time and the job pack area is taken from
**subpool 252, key 0**. A program that then runs in problem state, key 8 (the normal
started task) takes a protection exception, **S0C4 (INTC 0004)**, on its first store
into its own module: a writable C static, a non-constant global, a patched
instruction. `[tested]`

## Evidence (ufsd#64)

```
PSW AT ENTRY TO ABEND  078D2000 000ADD0A   ILC 4  INTC 0004
CDE  NM UFSD  EPA 000A5B18  XL 000204E8
SPQE ... SPID 252  KEY 0   DQE BLK 000A5000  LN 00021000
```

The failing instruction is the `ST` that increments a static counter inside the
module. Removing the APF entry made the abend go away.

## Why the same module runs through SVC authorization

A program that authorizes itself at run time (SVC 244, **ECO-0001**) is fetched in
key 8. Setting `JSCBAUTH` afterwards does not change the key of storage that is
already allocated, so the same store works. **A module that only ever ran this way can
fail on its first start from an APF library.** `[tested]`

## What to do

- No writable statics and no writable globals in a module that may run `AC(1)` from an
  APF library. Keep such values on the heap, on the stack, or in a control block of the
  program's own key.
- Test one start from an authorized library before a release (**MVS-SUP-0012**).

A commenter on ufsd#64 reports that linking without `AC(1)` also removes the abend.
That variant was not measured by the project.
