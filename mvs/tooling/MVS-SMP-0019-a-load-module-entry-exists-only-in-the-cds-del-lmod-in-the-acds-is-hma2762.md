---
id: MVS-SMP-0019
title: A load module entry exists only in the CDS — DEL LMOD under UCLIN ACDS is HMA2762 and RC 08; the statements after it in the block still run
status: tested
platform: [mvs38j]
sources:
  - "TK5 throwaway container, SMP 4 HMASMP LVL 04.48, 2026-11-12, jobs JOB00051 and JOB00059 (removal jobs of mvslovers/sdsf; raw output not kept, the note is the record of the run)"
  - "mvslovers/sdsf docs/books/guide/ug-install.typ, 'Free the Inventory Entries' (HMA2762, RC 8)"
  - "mvslovers/mvsmf docs/uninstall.md ('LMOD exists only in the CDS'; RESETRC between the CDS and ACDS blocks)"
verified_on: 2026-11-12
verified_platforms: ["TK5"]
applies_to: [sdsf, mvsmf, ufsd, ftpd, httpd]
tags: [smp, smp4, uclin, lmod, acds, cds, hma2762, hma2560, hma2550, uninstall, removal]
related: [MVS-SMP-0009, ECO-0007]
---

## The claims

1. **Only the target zone (CDS) has `LMOD` entries.** `UCLIN ACDS` with `DEL LMOD(name) .`
   gives, per statement: `[tested]`
   ```
   HMA2762 ** ILLEGAL UPDATE REQUEST ON SMPACDS LIBRARY
   HMA2560    UPDATE PROCESSING TERMINATED - UPDATE NOT COMPLETE
   ```
   and the UCLIN ends `HIGHEST RETURN CODE IS 08`. `LIST ACDS LMOD(...)` is a syntax error
   (`HMA2033`).
2. **The statements after the refused one in the same block are processed.** `[tested]`
3. **A removal job names `LMOD` only under `UCLIN CDS`**; it then ends RC 00. `[tested]`

## The evidence

JOB00059, one UCLIN step with a CDS block and then an ACDS block. The ACDS block had two
`DEL LMOD` ahead of 83 `DEL MAC`. The step gave 174 `HMA2550 UPDATE COMPLETE`, one for every
statement except the two ACDS `DEL LMOD`, and ended CC 0008. A `LIST` of the SYSMOD and its
elements in both zones then ended RC 04.

JOB00051: in the CDS all five deletes (SYSMOD, 2 MOD, 2 LMOD) gave `HMA2550`; in the ACDS the
SYSMOD and both MODs gave `HMA2550`, both LMODs `HMA2762`.

## Not measured

Whether a UCLIN block that *follows* the RC 08 block in the same step is skipped. It was after
`HMA2532` (MVS-SMP-0009, `HMA2293`), so keep `RESETRC .` between blocks. `[inferred]` The
processing of later statements within one block is the same for both messages
(MVS-SMP-0009, section 3).

Container results, not stand results.
