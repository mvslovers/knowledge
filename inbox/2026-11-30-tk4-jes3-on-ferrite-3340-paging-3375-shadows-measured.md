# MVS 3.8j TK4- with JES3 runs on Ferrite: paging on 3340-70, data sets on 3375, 3380-E and 3390-2, all volumes read-only with CCKD shadow files

Date: 2026-11-30. Measured on the Ferrite S/370 emulator (mvslovers/ferrite),
binary built from branch cloud/ibm3375 84c83cb (code-identical to
121e70b, the stack 3990 RDC + larger 3380/3390 models + 3340 + CCKD shadow
files + 3375, decisions D131-D134). Later rebased onto ferrite main e50dcd2 as
e807bb1 (#74), gated 18/18 before the rebase.

System: a TK4- JES3 complex (system A,
the JES3 global, JES3 main TK4A). Volumes are the release's base images with their
Hercules shadow files merged by `dasdcopy -o CCKD base sf=shadow out`.

## Before (2026-11-29, Ferrite f808faa)

NIP stopped at `IEA317A SPECIFY UNIT FOR SYS1.PAGELPA ON PAGE01`: all page
data sets are on PAGE00/PAGE01 (160/161), which are **3340-70** volumes, and
Ferrite had no 3340 (nor 3375).

## Configuration that runs

- 160/161 (PAGE00/PAGE01): 3340-70 behind a **3830** (`CNTLUNIT UNIT=3830`).
  On the 3830-2 a 3340 has no Sense ID (D132).
- 170 (WORK01), 270/271 (PUB001/PUB011): **3375** behind **3880**s (3880 only,
  Sense ID FF 3880 01 3375 00, D134).
- 280/281 (3380-E, PUB002 on 280): behind a **3990**. A 3380 over 887 cylinders
  attaches only to a 3990 (D131); CU 022 was changed from 3880 to 3990.
- 291 (PUB013): 3390-2.
- Every ckd device: `readonly = true` + `shadow = "shadow/<name>_*.<ext>"`
  (D133). Ferrite prints for each `FE0110I device 160: ./shadow/page00_1.160
  is written, ./dasd/page00.160 and its shadow files read`.

## Measured

- NIP passes. `IEA940I THE FOLLOWING PAGE DATA SETS ARE IN USE`:
  SYS1.PAGELPA, SYS1.PAGECSA, SYS1.DUPLEX, SYS1.PAGEL01, SYS1.PAGEL02 (all on
  the 3340s). Then `IEA370I PRIMARY SUBSYSTEM SELECTED IS JES3`.
- `IAT3100 JES3 3.0.0 SYSTEM WARMSTART ON 26.334 AS TK4A`; MVS038J.
- Job ACCDASD, JES3 job **0677**: per volume WORK01 170, PUB001 270, PUB011 271
  (3375), PUB002 280 (3380-E), PUB013 291 (3390-2): IEFBR14 pre-clean,
  IEBGENER writes 40 instream records to `HERC01.ACC.<tag>` (SPACE=(TRK,(5,5)),
  FB 80/3120), IEBCOMPR against the same data
  (`END OF JOB-TOTAL NUMBER OF RECORDS COMPARED = 00000040`, five times, no
  IEB221I), IEBGENER reads it to SYSOUT with DISP=(OLD,DELETE)
  (`IEF285I HERC01.ACC.W01 DELETED`). **All 20 steps COND CODE 0000.**
- No file in `dasd/` changed; writes landed only in `shadow/*_1.*`
  (e.g. page00_1.160 247 KB, page01_1.161 310 KB, work01_1.170 25 KB).

## Operator notes (JES3 on TK4-, this bed)

- IEA101A reply must be `/R 00,SYSP=J3` (bare `SYSP=J3` gives IEA305A).
- Warm start: `/R nn,W` (IAT3011), `/R nn,N` (IAT3012), then `/*S,JSS` —
  without it jobs are read but never scheduled.
- Reader 00C and printer 00E come up offline: `/*V,00C,ON`, `/*V,00E,ON`.
- The CR DSP ends after each deck: `/*CALL,CR,IN=00C` once **per deck**.
  Writer: `/*CALL,WTR,OUT=00E,WC=(A)`.
- JCL lines longer than 71 columns gave IEF618I/IEF621I (jobs 0663, 0664:
  `IEF452I ACCDASD JOB NOT RUN - JCL ERROR`) — a JCL authoring error, not
  Ferrite.

## Related measurement the same night

VM/370 CE V1R1.2 on its release packs with the release's 16 `ro sf=` devices
as Ferrite `readonly` + `shadow`: run 1 MAINT assembled
DMKDSP onto 394 (E) and copied the TEXT to 191 (A, VM50-4); after a fresh IPL
both files were there and `COMPARE` found them equal; all 19 base packs
sha256-identical before and after. Trap: if the first CMS command after IPL
CMS is `ACCESS`, CMS does not access the A disk (a control run without shadows
behaves the same).

## Still open

System B (the JES3 local) needs shared DASD between CPCs (the Hercules
SHRDPORT setup of the release), which Ferrite does not have yet (ferrite #81).
