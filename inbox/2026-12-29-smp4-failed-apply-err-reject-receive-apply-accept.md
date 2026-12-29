# SMP4: an APPLY that fails after deleting the old modules leaves the FUNCTION in `ERR` — REJECT plus a new RECEIVE and APPLY repairs it, and ACCEPT runs all the same

Measured 2026-12-29 on MVS 3.8j, SMP4 `HMASMP LVL 04.48`, in throwaway TK5 containers, each started
fresh. Container results, not stand results. Job numbers are container-local.

## Setup

- New level: UFSD 2.0.0 (FMID `TUFS200`), built from ufsd `b7e242b` with only the version changed,
  packaged with mbt `9175e28`. Predecessors from the published release assets.
- The FUNCTION has `++VER(Z038) DELETE(...)` for its predecessors and six `++MOD` with `LKLIB` (a staging
  library) and `DISTLIB`; the JCLIN is a selective `IEBCOPY`, the target library is `UFSD.LINKLIB`.
- Case A: 1.5.4 (`TUFS154`) applied and accepted before. Case B: 2.0.0-rc2 (`TUFS2R2`) applied, not accepted.
- The failure was provoked by a step between `APPLY CHECK` and `APPLY` that writes a member with
  `DCB=(RECFM=U,BLKSIZE=80)` into the staging library, so that `IEBCOPY` cannot read the module blocks
  (`IEB188I ... HAS RECORDS GREATER THAN BLKSIZE`).

## 1. State after the failed APPLY `[tested]`

`APPLY S(TUFS200) DIS(WRITE) .` ends RC 12. The old modules are deleted first, then every copy fails:

```
HMA2240    SUCCESSFULLY DELETED LMOD UFSD ON UFSLINK LIBRARY
HMA2382 ** COPY FAILED - MOD=UFSD - LMOD=UFSD - LIBRARY=UFSLINK - SYSMOD=TUFS200 - RETURN CODE=08
HMA3020    APPLY PROCESSING TERMINATED FOR SYSMOD TUFS200 - REASON = SYSTEM UTILITY FAILURE
HMA2050    APPLY PROCESSING COMPLETED - HIGHEST RETURN CODE IS 12
```

(case B; in case A the `HMA2240` lines name `LINKLIB` and four modules)

- The target library is **empty**.
- `LIST CDS` shows `STATUS = REC  APP  ERR`. **`APP` here does not mean anything was installed.**
- The predecessor carries `ERR` too (`REC APP ACC ERR` in case A, `REC APP ERR` in case B).
- The SYSMOD is still in the PTS (`STATUS = REC`).

## 2. The way back: REJECT, then RECEIVE and APPLY again `[tested]`

1. `REJECT SELECT(TUFS200) .` ends RC 0 (`HMA2270`). In the one run with a `LIST` after it (taken after the
   REJECT and the refused RESTORE of section 3), the CDS entry still read `REC APP ERR` and the libraries
   were unchanged.
2. The unchanged install job (RECEIVE, APPLY CHECK, APPLY) then copies all six modules. APPLY ends RC 0 in
   case B and RC 4 in case A (`HMA2461 SYSMOD TUFS154 NOT FOUND ON SMPSCDS LIBRARY` only).

Afterwards the CDS shows `REC APP` without `ERR`, ACCEPT ends RC 0, the modules carry `FMID` and `RMID`
`TUFS200`, and the started task reports 2.0.0. Both cases, repeated in a second independent run.

Without the REJECT, the same install job stops at RECEIVE: RC 08, `HMA3862 ** SYSMOD TUFS200 ALREADY
RECEIVED`.

**SMP itself does not require the REJECT.** `[tested, case A, once]` A separate job with `APPLY CHECK`
(RC 0) and `APPLY S(TUFS200) DIS(WRITE) .` (RC 4, `HMA2461`) copied all six modules for the SYSMOD in `ERR`
state, without further operands, and ACCEPT ended RC 0 afterwards. It needs an intact staging library.

## 3. RESTORE is refused `[tested, case B, once]`

```
RESTORE S(TUFS200) DIS(WRITE) .
HMA2452 ** SYSMOD TUFS200 SELECTED FOR RESTORE DELETES SYSMODS
HMA3703 ** RESTORE PROCESSING TERMINATED BECAUSE FUNCTION SYSMOD TUFS200 FAILED
HMA2050    RESTORE PROCESSING COMPLETED - HIGHEST RETURN CODE IS 12
```

This RESTORE was run **after** the REJECT of section 2. RESTORE without a preceding REJECT was not run.

## 4. ACCEPT runs for a FUNCTION in `ERR` state `[tested]`

`ACCEPT S(TUFS200) DIS(WRITE) .`, no `BYPASS`. ACCEPT copies from the `LKLIB` into the distribution
library (`COPY OUTDD=AUFSDLOD,INDD=UFSDLOAD`), not from the target library.

### 4a. Staging library intact again: RC 0, target library still empty (cases A and B)

The staging library had been refilled by submitting the install job a second time (which ends RC 08).

```
ACCEPT    HMA2270 ACCEPT PROCESSING SUCCESSFULLY COMPLETED FOR SYSMOD TUFS200
SMPCDS    TUFS200   STATUS = REC  APP  ACC  ERR
SMPACDS   TUFS200   STATUS = REC  APP  ACC  RGN
SMPPTS    TUFS200   not found
```

`UFSD.LINKLIB` stays empty and the started task abends S806. **RC 0, and an ACDS entry without `ERR`,
although nothing was ever installed.**

From here `REJECT SELECT(TUFS200) .` ends RC 12 (`HMA2462 ** SYSMOD TUFS200 NOT FOUND ON SMPPTS LIBRARY`).
The install job can be submitted again without it: RECEIVE succeeds, APPLY copies the six modules (RC 0 in
case B, RC 4 in case A), ACCEPT ends RC 0 and the install is complete.

### 4b. Staging library still damaged: RC 12, accepted predecessor modules deleted (case A only)

ACCEPT first deletes the predecessor's modules from the distribution library (`HMA2240 SUCCESSFULLY DELETED
MODULE UFSD ON AUFSDLOD LIBRARY`), then every copy fails. The distribution library is left **empty**, and
`TUFS200` shows `REC ACC ERR` in the ACDS. REJECT (RC 0), the install job (APPLY RC 4) and ACCEPT (RC 0)
repaired this as well.

### Consequence for guarded jobs

The accept job of the package runs `LIST CDS SYSMOD(TUFS200) .` first and skips ACCEPT if that fails.
**The LIST ends RC 0 for an entry in `ERR` state**, so ACCEPT runs. A guard has to read `STATUS`, and the
install has to be checked by the member list of the target library. Public follow-up: mbt#407.

## Relation to existing documents

- `MVS-SMP-0013`: agrees. After ACCEPT, REJECT ends RC 12 with `HMA2462` and the PTS entry is gone. Added
  here: the same level can still be installed again with RECEIVE and APPLY, and `HMA2452` has a second text,
  `SELECTED FOR RESTORE DELETES SYSMODS`, for a FUNCTION that was not accepted. `0013` is about going back to
  an earlier level; this note did not do that.
- `MVS-SMP-0015`: agrees on APPLY RC 4 with `HMA2461` and on `HMA3862` for a received SYSMOD. There, APPLY
  and ACCEPT still ran after the RC 08; the job used here runs APPLY CHECK and APPLY only after a clean
  RECEIVE. That is a difference between the jobs. A failed APPLY is not covered there.
- `MVS-SMP-0002`: fits. The receive state lives in the PTS; after ACCEPT the entry is gone, so RECEIVE
  succeeds again.
- `MVS-SMP-0017`: the `REJECT` indicator of the PTS SYSTEM entry concerns a RESTORE that succeeds. Here none
  did, and the PTS options were neither listed nor changed.

## Not measured

- MVS/CE.
- An APPLY step that abends or is cancelled.
- Causes on the target side (for example a full target library); those have to be removed first.
- Case B with rc2 accepted.
- Case B: ACCEPT directly after the failed APPLY, with the staging library still damaged.
- Case B: APPLY without REJECT.
- RESTORE without a preceding REJECT, and RESTORE of a cleanly applied FUNCTION with `DELETE`.

## Jobs

One container per line. Return codes other than 0000 in brackets.

| Run | Jobs |
|---|---|
| A, repair | install 1.5.4 JOB00012, accept JOB00013, damaged install JOB00014 (0012), REJECT JOB00016, install JOB00017 (0004), accept JOB00019 |
| B, repair | install rc2 JOB00012, damaged install JOB00013 (0012), REJECT JOB00015, install JOB00016, accept JOB00018 |
| A, second run | damaged install JOB00014 (0012), REJECT JOB00016, install JOB00017 (0004), accept JOB00020 |
| B, second run | damaged install JOB00013 (0012), REJECT JOB00015, install JOB00016, accept JOB00019 |
| 4a, case A | damaged install JOB00014 (0012), install again JOB00015 (0008), ACCEPT JOB00016, REJECT JOB00018 (0012), install JOB00019 (0004), accept JOB00021 |
| 4a, case B | damaged install JOB00013 (0012), install again JOB00015 (0008), ACCEPT JOB00016, REJECT JOB00018 (0012), install JOB00019, accept JOB00022 |
| 4b | ACCEPT JOB00015 (0012), REJECT JOB00017, install JOB00018 (0004), accept JOB00020 |
| APPLY without REJECT | install again JOB00016 (0008), APPLY CHECK JOB00017, APPLY JOB00018 (0004), accept JOB00020 |
| RESTORE (case B) | damaged install JOB00013 (0012), REJECT JOB00016, RESTORE JOB00017 (0012), install JOB00019 |
