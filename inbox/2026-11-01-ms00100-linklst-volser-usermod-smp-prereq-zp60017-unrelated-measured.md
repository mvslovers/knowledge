# MS00100 (IEAVNP03) allows `dsn(volser)` in LNKLST00; as an SMP prerequisite it satisfies APPLY but never ACCEPT; ZP60017 is unrelated

Source: brexx370#554 (BREXX/370 3.0.0 must find its own load library without STEPLIB), 2026-11-01.
Platform: own throwaway containers, one MVS/CE and one TK5. Container results, not stand results.
Maintainer approved this inbox entry.

## What MS00100 is

- USERMOD `MS00100`: `++VER(Z038) FMID(EBB1102) PRE(TNIP800)`, `++ZAP(IEAVNP03) DISTLIB(AOSC5)`.
  It patches the NIP module IEAVNP03 so that a `SYS1.PARMLIB(LNKLST00)` entry may be written as
  `dsn(volser),` (or `dsn(******),` for the IPL volume) instead of a catalogued name only.
  Origin: James Purdy (SPLA #030, CBT Overflow V466 #130), reworked by Jay Moseley 2020 and by
  Rob Prins 2023 (`REWORK(20230906)`).
- **TK5** has it: `LIST CDS SYSMOD(MS00100)` shows `USERMOD REC APP`, requisite `PRE VER(001)=TNIP800`,
  `SZAP=IEAVNP03`, and the IEAVNP03 MOD entry carries `UMID=MS00100`. It is in the CDS only: it is
  **not ACC**, not in the ACDS.
- **Stock MVS/CE** does not have it. Without it the NIP reads LNKLST00 by data set name only;
  `BREXX.LINKLIB(MVSRES),` gives `IEA327I` at IPL and the entry is dropped. After
  `RECEIVE`/`APPLY` of the TK5 source (`SYS1.SMPPTS(MS00100)`, same id `MS00100`) MVS/CE shows the
  identical CDS entry (JOB00044 on the MVS/CE container) and the volser form works.

## It is not ZP60017

ZP60017 (IEAVNP13, master trace table subpool 229 -> 231, `VER 0076 92E5,A028` / `REP 0076 92E7,A028`)
is in both TK5 and MVS/CE and has nothing to do with LNKLST. Its dates were re-derived from the
binaries with `idrdump370` (TK5 13274, MVS/CE 26213). The `dsn(volser)` capability is MS00100 on
IEAVNP03 alone.

## Master catalog is no way around it

A master catalog entry with HLQ `BREXX` and the alias `BREXX` in the user catalog cannot coexist
(`IDC3013I`). A name-only LNKLST00 entry for a data set reached through an alias gives `IEA327I`.
The master-catalog route works (V3R0M0D without STEPLIB after IPL) but changes the user's catalog
structure; the maintainer dropped it.

## SMP4 requisite checks (HMASMP 04.48), measured

Test FMID `TTST011` built with mbt 3.0.0-rc2 (`[smp] prereq = ["MS00100"]` renders as
`++VER(Z038) REQ(MS00100)`; mbt cannot write `PRE` there). PRE and REQ gave the same behaviour in
every test below.

| Case | Result |
|---|---|
| MVS/CE, no MS00100 anywhere, APPLY CHECK | RC 12, JOB00039 |
| MVS/CE, MS00100 only as an `IMASPZAP` zap of IEAVNP03 (not a SYSMOD), APPLY CHECK | RC 12, JOB00042 |
| MVS/CE, MS00100 applied through SMP, APPLY CHECK | RC 0, JOB00045 (REQ), JOB00048 (PRE) |
| `PRE(MS00101)` (not present) | RC 12, `--- MS00101 PRE`, JOB00050 |
| TK5 container, RECEIVE, APPLYCHK, APPLY of `TTST011` with `REQ(MS00100)` | all RC 0 (JOB00049 on the TK5 container; target libraries on TK5RES/TK5DLB) |
| TK5 container, ACCEPT of the same | **RC 12** (same job) |
| MVS/CE, APPLY then ACCEPT | APPLY RC 0 (JOB00052 PRE, JOB00055 REQ), ACCEPT RC 12 (JOB00052, JOB00056) |
| MVS/CE, `ACCEPT S(MS00100)` | `HMA3652 ** SELECTED USERMOD MS00100 CANNOT BE ACCEPTED UNLESS USERMODS IS SPECIFIED` (JOB00065) |
| MVS/CE, `ACCEPT S(MS00100) USERMODS` | `HMA3022 ... MISSING/NOGO REQUISITES: --- TNIP800 PRE`, RC 12 (JOB00066) |
| MVS/CE, `ACCEPT S(TTST011) BYPASS(REQ)` | `HMA3590 --- MS00100 REQ BYPASSED`, `HMA2270 ACCEPT ... SUCCESSFULLY COMPLETED`, RC 04 (JOB00057) |
| MVS/CE, RESTORE of the applied function with an unmet requisite | RC 12 (JOB00053) |

- The requisite check reads the **CDS** for APPLY, the **ACDS** for ACCEPT. An `IMASPZAP`-only zap
  is invisible to both.
- MS00100 cannot be accepted on a TK5 or MVS/CE image because its own requisite TNIP800 is not
  accepted either. So **any FMID with a requisite on MS00100 applies but cannot be accepted without
  `BYPASS`**.
- Message texts for a missing requisite:
  ```
  HMA3022 ** APPLY PROCESSING TERMINATED FOR SYSMOD TTST011 - REASON = MISSING/NOGO REQUISITES:
  HMA3590     --- MS00100 REQ
  HMA3703 ** APPLY PROCESSING TERMINATED BECAUSE FUNCTION SYSMOD TTST011 FAILED
  ```
  (`PRE` instead of `REQ` when the ++VER says PRE.) Return code 12.
- An mbt-generated install job lets ACCEPT run after a failed APPLYCHK (its COND refers to a skipped
  step), so the whole job ends RC 12 and the log has the HMA3022 text twice.
- `PRE` on a FUNCTION naming a USERMOD of another FMID is accepted by SMP4 (RECEIVE and APPLY CHECK
  fine).

## The link-list form, measured on MVS/CE with MS00100 applied

`SYS1.PARMLIB(LNKLST00)` rewritten with `BREXX.LINKLIB(MVSRES),` between `SYS1.LINKLIB,` and
`SYS2.LINKLIB,` (JOB00060), then re-IPL with the Hercules API (`/Z EOD`, then `sysclear`/`ipl`).
No `IEA327I`. `PGM=BREXX`, `PGM=REXX`, `PGM=RX` without STEPLIB:

| Job | State | `say version()` |
|---|---|---|
| JOB00058 | before, old modules in SYS2.LINKLIB | `V2R5M3` (BREXX/REXX/RX); `V3R0M0D` with STEPLIB |
| JOB00061 | after IPL, old modules still in SYS2.LINKLIB | `V3R0M0D` x3 (the new entry comes first) |
| JOB00063 | six old members (`BREXX`, `REXX`, `RX`, `IRXVTOC`, `IRXVSMIO`, `IRXVSMTR`) deleted from SYS2.LINKLIB with TSO `DELETE`, `IDC0549I` each | |
| JOB00064 | after another IPL | `V3R0M0D` x3 |

Copies of the old modules are in `BREXX.V2R5M3.LINKLIB`, so the removal is reversible.
