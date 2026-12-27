# RAKF 2.0.0 and BREXX/370 3.1.0 on Jay Moseley's V8 sysgen: what the installs do (measured)

Date: 2026-11-14/15. Source: mvslovers/mvsce, branch p21-security-rexx
(PR #16), stages s6 (BREXX/370) and s7 (RAKF). System: Jay Moseley V8
sysgen (objects of August 2025), Hercules 4.10.0.11800 (ga29f6c48), local
macOS build. Logs: build/logs/s6.log, s7.log, s7-2-prt00e.txt,
smp-s6.txt, smp-s7.txt of that build (not kept in git).

## RAKF 2.0.0 install_rakf.jcl on Jay V8

- The released `install_rakf.jcl` (v2.0.0, sha256 5918e165...) is one job,
  RAKFINST, 53 steps. It is 80-byte EBCDIC records; step SHADLOAD carries
  the salted SHA-256 hashes as binary cards, so it must go through a
  reader in EBCDIC mode (Hercules `3505 ... sockdev ... ebcdic`). Sent so
  through 01A (READER2), it ran unchanged.
- Step codes measured: DELETE 08 and APPLYR 04 (the job's own stated
  expectations), and 12 in RAK00014, RAK00013, ZJW00031, RESTORE and
  RECEIVE: each first REJECTs or RESTOREs something a V8 system never had
  (`HMA2452 ... HAS NOT BEEN APPLIED`, `HMA2462 ... NOT FOUND ON SMPPTS`),
  then receives (`HMA3930 SUCCESSFULLY RECEIVED`) and applies it in the
  same or the next step. ZJW00032 (APPLY ZJW0003) ends 04. All others 00.
- Result (LIST CDS after the IPL with CLPA): TRKF200 REC APP ACC; RAK0001
  (IGC0024D, SVC 244), ZJW0003 REWORK(20260828) (MSTJCL00 DDs for the RAKF
  tables incl. RAKFSHAD) and JLM0003 REWORK(20261008) applied.
- **Jay V8's own JLM0003 is replaced.** Jay's USERMODS job applies a
  JLM0003 (TSO authorized command table IKJEFTE2). RAKF's step RESTORE
  does `RESTORE S(NJE0001,JLM0003)`: NJE0001 is not on V8 (`HMA2452`,
  RC 08 for the statement), JLM0003 is restored (`HMA2270 RESTORE
  PROCESSING SUCCESSFULLY COMPLETED FOR SYSMOD JLM0003`, IKJEFTE2 relinked
  into IKJEFT02 in LPALIB), then RAKF's rework is received (`HMA3930`) and
  applied (`HMA2270 APPLY ...`, `SUP(NJE0001)`).
  RAKF's table holds all 21 entries of Jay's plus BREXX, CDSCB, LISTP,
  LISTUSER, LU, NJE38, RECEIVE, RECV, REXX, RPFV, RX, TRANSMIT, XMIT.
- **Between the APPLY and the IPL with CLPA the system is inconsistent.**
  An SMP LIST job run right after RAKFINST, without IPL, abended SE82
  (SVC 130, RACHECK): LPA still has the old modules, LPALIB RAKF's. After
  the IPL with CLPA the same job ran RC 00.
- After the IPL: `RAKF0010I STC INIT STARTED USING DEFAULT STC ACCOUNT`
  for started tasks, `RAKF0011I JOB STARTED USING DEFAULT PROD ACCOUNT`
  for a batch job without USER=. A job with `USER=IBMUSER,PASSWORD=SYS1`
  ran. With a wrong password: `IEF722I RKFBAD - FAILED - INVALID PASSWORD
  GIVEN`, `$HASP396 RKFBAD TERMINATED`, the job never starts; no ICH408I
  on the console.
- Its EXECSORT and three more steps run `PGM=BREXX` with
  `RXLIB DD DSN=BREXX.CURRENT.RXLIB`. That name is a catalog alias MVS/CE
  defines (MVS-sysgen/sysgen jcl/brexx.jcl, `DEFINE ALIAS ...
  RELATE(BREXX.V2R5M3.RXLIB)`); BREXX/370 3.x does not define it. Filed as
  mvslovers/RAKF#55. mvsce defines `BREXX.CURRENT.RXLIB` -> `BREXX.RXLIB`.

## BREXX/370 3.1.0 on Jay V8

- Jay's system has no TSO RECEIVE; the release's inst.jcl uses it for the
  six XMIT files. RECV370 (SYSC.LINKLIB, Jay's SYSCPK) restores them from
  an unlabelled tape (FB 80, BLKSIZE 3120) just as well: all six steps
  RC 00, then RECV/APPLYCHK/APPLY 00, accept job 00.
- BREXX.LINKLIB(******) in LNKLST00 (Jay V8 has MS00100 REWORK(20230906),
  Rob Prins' version): after an IPL `PGM=BREXX` without STEPLIB runs
  (`BREXX/370 V3R1M0 (Nov  6 2026)`).
- `ACCEPT SELECT(UY16532)` on V8: RC 04, as issue MVS-sysgen/sysgen#65
  says for MVS/CE.
- ZMG0001's `$INSTALL`: REJECT step RC 12 on a system without ZMG0001,
  RECEIVE + APPLY CHECK 00; ZMG01AP 00. ZMG0001 REC APP. `%HELLO` in batch
  TSO (IKJEFT01, SYSEXEC DD) runs a `/* REXX */` member through BREXX.
- ZP60038 REWORK(20261106) (Rob Prins) over V8's applied REWORK(20190727):
  its `$INSTALL` (TYPRUN=HOLD) REJECT + RECEIVE step ends 04, APPLY 00.
  LIST CDS shows no rework date, but `SYS1.SMPPTS(ZP60038)` (readable on
  the host with dasdpdsu, PTS member names are not encoded) holds
  `++USERMOD(ZP60038) REWORK(20261106)`: SMP took the higher rework of an
  applied SYSMOD.

## Small traps

- IEBUPDTE `./ REPL` under `PARM=NEW` ends RC 04: `IEB807I INVALID
  OPERATION`, member skipped. REPL needs `PARM=MOD` with SYSUT1 and
  SYSUT2.
- A batch BREXX step without REGION abended 106-C (`IEA703I 106-C ...
  MODULE ACCESSED BREXX`); with REGION=8192K it ran. The same run also
  fixed the test's in-stream data (next point), so the REGION is the
  likely cause, not an isolated one.
- In a JCL deck, `/* REXX */` in column 1 inside `DD *` ends the data;
  use `DD DATA,DLM=@@`.
- Under RAKF 2.0.0 a batch job without USER= (RAKF default account) ends
  S913 opening SYS1.PARMLIB for update; with USER=IBMUSER it runs.
- MVS picks the next free tape drive for a job's mount when the tape of a
  previous job is still on the first (IEF233A M 101 after a job used 100).
