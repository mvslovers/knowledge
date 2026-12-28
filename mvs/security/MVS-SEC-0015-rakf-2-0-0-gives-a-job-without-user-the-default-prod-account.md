---
id: MVS-SEC-0015
title: Under RAKF 2.0.0 a batch job without USER= runs as PROD (RAKF0011I) and cannot update SYS1.PARMLIB (S913); a wrong password stops the job at IEF722I
status: tested
platform: [mvs38j]
sources:
  - "Jay Moseley V8 with RAKF 2.0.0 after the CLPA IPL, 2026-11-14/15; logs not kept, the note is the record of the run"
  - "RAKF v2.0.0 (mvslovers/RAKF a4d101e): SRCLIB/ICHSFR00.hlasm (RACISBAT, STCUID/PRODUID, WTOMSG10/11), profiles.txt (DATASET * READ, ADMIN and STCGROUP ALTER)"
verified_on: 2026-11-15
verified_platforms: ["Jay Moseley installMVS V8"]
applies_to: [mbt, mvs-docker]
tags: [rakf, rakf-2.0.0, batch, user, password, prod, prdgroup, s913, rakf0010i, rakf0011i, ief722i]
related: [MVS-SEC-0012, MVS-SEC-0014]
---

## The claims

- **A batch job without `USER=` gets the default account**: `RAKF0011I JOB STARTED USING
  DEFAULT PROD ACCOUNT`; a started task not in USERS gets `RAKF0010I STC ... DEFAULT STC
  ACCOUNT`. `[tested]` The accounts are `PROD`/`PRDGROUP` and `STC`/`STCGROUP`. `[source]`
  (For started tasks see MVS-SEC-0012.)
- **Such a batch job ends S913 opening `SYS1.PARMLIB` for update**; with `USER=IBMUSER` it
  runs. `[tested]` The release profiles give `DATASET *` only `READ` to everybody and `ALTER`
  to `ADMIN` and `STCGROUP`. `[source]` That this is the reason is `[inferred]`.
- **A wrong password stops the job before it starts**: `IEF722I RKFBAD - FAILED - INVALID
  PASSWORD GIVEN`, `$HASP396 RKFBAD TERMINATED`; no `ICH408I` on the console. `[tested]`

An install job that writes system libraries therefore needs `USER=` and `PASSWORD=`, or has
to be submitted by a user whose id JES2 puts into it.
