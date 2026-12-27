# IEBUPDTE: PARM=NEW without SYSUT1 replaces existing members with ./ ADD

Date: 2026-11-10. Tip from Rob Prins (TK5 maintainer), measured the same day on MVS/CE (own container, mvsce-target, MVS/CE 3.0.0 image). Found while preparing the SDSF preview install job (project `sdsf`).

## Finding

To put members into an existing PDS and replace them if they are there, use **`PARM=NEW` and no `//SYSUT1`**, with `./ ADD`. IEBUPDTE then stows each member over an existing one of the same name.

With `PARM=MOD` and `SYSUT1` = `SYSUT2` (the usual "update in place"), `./ ADD` of a member that exists is refused: the member stays as it was and the step ends with condition code 4. An install job written that way works once and fails on the second run. `PARM=MOD` is meant for `./ CHANGE` (updating records of a member by sequence number), as Rob added; to put whole members in, `PARM=NEW` with `./ ADD`. (The `./ CHANGE` use was not measured here.)

## Measurement

One job, `IBMUSER.UPD.TEST` (FB 80/3120):

| Step | Control | Result |
|---|---|---|
| MAKE | `PARM=NEW`, SYSUT2 new, `./ ADD NAME=TEST` (text OLD) | RC 0, `IEB817I MEMBER NAME (TEST) NOT FOUND IN NM DIRECTORY. STOWED WITH TTR.` |
| AGAIN | `PARM=NEW`, no SYSUT1, SYSUT2 `DISP=SHR`, `./ ADD NAME=TEST` (NEW) and `./ ADD NAME=SECOND` (TWO) | RC 0, `IEB816I MEMBER NAME (TEST) FOUND IN NM DIRECTORY. TTR IS NOW ALTERED.`; SECOND stowed as new |
| MOD | `PARM=MOD`, SYSUT1 = SYSUT2, `./ ADD NAME=TEST` (MOD) | RC 4, `IEB816I MEMBER NAME (TEST) FOUND`, `IEB807I INVALID OPERATION.`, `IEB808I TERMINATED THIS MEMBER` |

Afterwards TEST held `NEW` and SECOND `TWO` (read back through mvsMF).

## Side note

mvsMF refuses a submitted job whose JOB card leaves no room for the `NOTIFY`, `USER` and `PASSWORD` operands it adds: `{"rc":8,"reason":12,"message":"JOB card too long: ..."}`. A short JOB card (no continuation) avoids it.

## Source

Rob Prins on Discord, 2026-11-10 ("In the JCL, use parm=NEW in IEBUPDTE. Even if the member exist. With PARM=NEW, you can omit //SYSUT1"; "parm=mod is for ./ CHANGE"). Job ZUPD in container `t33c09e` (removed). Project `sdsf`, the preview's `INSTALL.jcl` used `PARM=MOD` and could not be run twice.
