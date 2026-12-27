# TK5 ships NJE38 v2.5.0 (installed, not started); the BREXX NJE subtask works only authorized

Source: test of BREXX/370 `__NJEREGISTER` / `__NJERECEIVE` / `__NJEDEREGISTER`, brexx370#328, 2026-10-31.
Platform: TK5 (Update 5), own throwaway container. Container result, not a stand result.
Maintainer approved this inbox entry.

## Correction

`2026-10-21-rakf-jesspool-class-return-codes-and-jes2-node-measured.md` says "No NJE38 data sets in
either image". For **TK5 that is wrong**. For MVS/CE it was not re-measured here.

TK5 contains NJE38 v2.5.0:

- IDCAMS LISTCAT shows `NJE38.NETSPOOL`, `NJE38.CONFIG`, `NJE38.MACLIB` and `NJE38.ASMSRC`,
  cataloged in `SYS1.UCAT.TSO`.
- `LNKLST00` contains `NJE38.AUTHLIB`.
- A listing through the mvsMF data set level filter (`dslevel`) does **not** show these data
  sets. That is the likely reason they were missed.
- NJE38 is not started by default. `/S NJE38` starts it.

Check an image for NJE38 with LISTCAT and the LNKLST members, not with `dslevel`.

## NJE38 client from BREXX, measured

BREXX built from `master` against libc370 2.8.1, deployed into a development load library that
was added to `SYS1.PARMLIB(IEAAPF00)` (followed by an IPL), NJE38 started with `/S NJE38`.

| Job | Test | Result |
|---|---|---|
| JOB00051 | init, register `HERC01`, receive with timeout argument 2000 and no traffic, deregister | register 0, receive 3 (`#TIMEOUT`), deregister 0, RC 0 |
| JOB00056 + JOB00057 | JOB00056 registers and receives with timeout argument 45000; JOB00057 sends `NJE38 MSG MVSA HERC01 HELLO FROM A SECOND JOB` from a TMP step | receive 1 (`#MSG`), data `From HERC01: HELLO FROM A SECOND JOB`, deregister 0, RC 0 |

So the subtask is created, registers with NJERLY, receives and is cleaned up. The earlier
hypothesis for brexx370#328 (no `IDENTIFY CTHREAD`, so the subtask cannot start) does not hold
for a build against libc370 2.8.1.

## Constraints and defects seen (same run)

- **The BREXX must be APF-authorized.** In an unauthorized step the calls end with S102, S047 or
  SA03, depending on the call. Nothing in the functions checks for this first.
- `__NJEDEREGISTER` without a prior `__NJERECEIVE`: ABEND S102 (JOB00053). The ECB it posts only
  exists once the first receive has started the subtask.
- Step exit without `__NJEDEREGISTER`: ABEND SA03 (JOB00052), the subtask is still waiting.
- `__NJEDEREGISTER` does not uppercase its argument (`__NJEREGISTER` does); a lowercase user
  returns 28.
- `__NJESEND` in plain batch returns -3 (JOB00054); it issues `NJE38 MSG` through a TMP-only
  command path. A following `__NJERECEIVE` returned 4 and the step ended with SA03.
- Under a TMP (JOB00055, `IKJEFT01`): CC 12, subtask S047. The NJE38 started task later ended with
  S0C1 and had to be restarted. Not separated from a stale started-task flag left by the earlier
  abend, so how much of it comes from BREXX is open; it needs a repeat with a fresh NJE38.
