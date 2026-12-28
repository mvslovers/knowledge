---
id: MVS-JCL-0010
title: IEBUPDTE — PARM=NEW without SYSUT1 replaces existing members with ./ ADD; PARM=MOD refuses the ADD (RC 4), and PARM=NEW refuses ./ REPL
status: tested
platform: [mvs38j]
sources:
  - "MVS/CE 3.0.0 own container, 2026-11-10, job IBMUSER.UPD.TEST (FB 80/3120), members read back through mvsMF; raw output not kept, the note is the record of the run (tip from the TK5 maintainer)"
  - "Jay Moseley V8, 2026-11-14/15: ./ REPL under PARM=NEW (same kind of record)"
verified_on: 2026-11-10
verified_platforms: ["MVS/CE 3.0.0", "Jay Moseley installMVS V8"]
applies_to: [sdsf, mbt]
tags: [iebupdte, parm-new, parm-mod, sysut1, add, repl, pds, install-job, ieb807i, ieb816i, ieb817i]
related: [MVS-JCL-0011]
---

## The claims

- **To put whole members into an existing PDS, replacing those that exist: `PARM=NEW`, no
  `//SYSUT1`, `./ ADD`.** `[tested]`
- **With `PARM=MOD` and `SYSUT1` = `SYSUT2`, `./ ADD` of an existing member is refused**: the
  member stays, the step ends CC 4. An install job written so works once and fails on the second
  run. `[tested]`
- **`./ REPL` under `PARM=NEW` is refused** (`IEB807I INVALID OPERATION`, member skipped, RC 04).
  `REPL` needs `PARM=MOD` with `SYSUT1` and `SYSUT2`. `[tested]` `PARM=MOD` is also what
  `./ CHANGE` is for; that was not measured here. `[assumed]`

## The evidence

| Step | Control | Result |
|---|---|---|
| MAKE | `PARM=NEW`, new SYSUT2, `./ ADD NAME=TEST` (text OLD) | RC 0, `IEB817I MEMBER NAME (TEST) NOT FOUND IN NM DIRECTORY. STOWED WITH TTR.` |
| AGAIN | `PARM=NEW`, no SYSUT1, SYSUT2 `DISP=SHR`, `./ ADD` of TEST (NEW) and SECOND (TWO) | RC 0, `IEB816I MEMBER NAME (TEST) FOUND IN NM DIRECTORY. TTR IS NOW ALTERED.` |
| MOD | `PARM=MOD`, SYSUT1 = SYSUT2, `./ ADD NAME=TEST` | RC 4, `IEB816I`, `IEB807I INVALID OPERATION.`, `IEB808I TERMINATED THIS MEMBER` |

Afterwards TEST held `NEW` and SECOND `TWO`.
