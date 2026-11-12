# SMP 4: `DEL LMOD` under `UCLIN ACDS` gives HMA2762 and RC 08, and does not stop the statements after it

Date: 2026-11-12. Source: sdsf session (mvslovers/sdsf, removal steps of
`docs/installation.md`), measured in a throwaway TK5 container (HMASMP LVL
04.48), jobs JOB00051 and JOB00059.

## Measured

- **A load module entry exists only in the CDS.** In the ACDS, each
  `DEL LMOD(name) .` gives

  ```
  HMA2762 ** ILLEGAL UPDATE REQUEST ON SMPACDS LIBRARY
  HMA2560    UPDATE PROCESSING TERMINATED - UPDATE NOT COMPLETE
  ```

  and the UCLIN ends with `HIGHEST RETURN CODE IS 08` (step CC 0008).
  `LIST ACDS LMOD(...)` is a syntax error (`HMA2033`).
- **HMA2762 does not stop the statements after it.** JOB00059 had one
  UCLIN step with a CDS block and an ACDS block. The ACDS block put two
  `DEL LMOD` before 83 `DEL MAC`. There were 174 `HMA2550 UPDATE COMPLETE`, one
  for every statement except the two ACDS `DEL LMOD`, and all ACDS MACs after
  the errors were deleted. A `LIST` of the SYSMOD and its elements in both
  zones then ended RC 04 (not found).
- This differs from `HMA2532` (a `DEL` of an entry that does not exist),
  which smp.md records as suppressing the rest of the step.
- In JOB00051, five deletes in the CDS (SYSMOD, 2 MOD, 2 LMOD) all gave
  `HMA2550`. In the ACDS, the SYSMOD and both MODs gave `HMA2550` and both
  LMODs gave `HMA2762`.

## Consequence

A removal UCLIN names `LMOD` only under `UCLIN CDS`. Then the step ends with
RC 00. mvsMF's `docs/uninstall.md` already does this ("`LMOD` exists only in
the CDS").
