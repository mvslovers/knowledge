---
id: MVS-SMP-0020
title: A product installed through DD LINKLIB is written to SYS1.LINKLIB by a later SYSMOD or RESTORE run with the plain SMP procedure — RC 0, the product library untouched
status: tested
platform: [mvs38j]
sources:
  - "Own throwaway MVS/CE and TK5 Update 5 containers, SMP 4 HMASMP LVL 04.48, 2026-11-01; throwaway FMIDs TZQV/TZQW/TZQX/TZQY and USERMODs ZZQ0001/ZZQ0002; job numbers (MVS/CE / TK5) are per container; raw output not kept, the note is the record of the run. Image digests, read after the run: mvsce sha256:7ce810ce0fba609af00c14293d0532348a0bca3945d1a5b24adbdab2da7779e8, tk5 sha256:2e4210c4c2d21c9dfd31199139d7142cc3d2c6bf593d5258dd612325c29c14c6"
  - "mbt internal/dist (dd_test.go: a procedure DD as target_dd is refused), origin/main"
verified_on: 2026-11-01
verified_platforms: ["MVS/CE 3.0.0", "TK5 Update 5"]
applies_to: [mbt, ufsd, ftpd, httpd, mvsmf, brexx370]
tags: [smp, smp4, ddname, linklib, sys1.linklib, usermod, ptf, restore, apply, hma2380, hma2832, smpapp]
related: [MVS-SMP-0010, MVS-SMP-0004, MVS-SMP-0007, ECO-0007]
---

## The claims

1. **SMP records the ddname of an element, not the data set** (MVS-SMP-0010). `SMPREC` and
   `SMPAPP` (both systems) and `SMPACC` (TK5; MVS/CE has none) define `LINKLIB` as
   `SYS1.LINKLIB`. `[tested]`
2. **A follow-up SYSMOD applied without the product's own DD card writes the module into
   `SYS1.LINKLIB` as a new member, RC 0.** The product library keeps the old module, and the
   CDS says the SYSMOD is applied. `[tested]`
3. **A RESTORE of it, given only the distribution library card, writes the previous level into
   `SYS1.LINKLIB`, RC 0.** An orphan copy stays there. `[tested]`
4. **A ddname that no SMP procedure defines fails loud instead**: `HMA2832`, RC 12, nothing
   written. `[tested]`

## The evidence

Product installed with `//HMASMP.LINKLIB` overridden to its own library (COPY-style JCLIN):
RECEIVE, APPLY, ACCEPT all RC 0 (jobs 45 / 52), `SYS1.LINKLIB` unchanged, CDS LMOD
`SYSTEM LIBRARY = LINKLIB`.

| Later run | Card for `LINKLIB` | Result |
|---|---|---|
| RECEIVE, APPLY CHECK, APPLY of a USERMOD (49 / 56) | none | RC 0, `HMA2380 ... LIBRARY=LINKLIB`; `SYS1.LINKLIB` 915 → 916 (MVS/CE), 916 → 917 (TK5) members, content checked by IEBGENER (51 / 58) |
| RESTORE, no DLIB card (52 / 59) | none | RC 12, `HMA2832 AZQXLOD DDCARD MISSING FOR ELEMENT`, nothing written |
| RESTORE, with DLIB card (53 / 60) | none | RC 0, previous level replaces the member in `SYS1.LINKLIB`; product library untouched |
| Same product under DD `ZQYLINK`: APPLY CHECK, APPLY (58 / 77), RESTORE (62 / 81) | none | RC 12, `HMA2832 ZQYLINK DDCARD MISSING FOR LOAD MODULE` |
| Same, with the card: APPLY (61 / 80), RESTORE (65 / 84) | given | RC 0 |

A RESTOREd SYSMOD has to be received again before a second APPLY (`HMA4012`, the
`REJECT` indicator, MVS-SMP-0017).

A card that overrides a procedure DD must come before any added card, or the procedure's DD
wins silently (`ECO-0007`). `[tested]`

## What it means for packages

- A product library never gets a ddname of the SMP procedures (`LINKLIB`, `SAMPLIB`, `MACLIB`,
  `PROCLIB`, `CMDLIB`, ...). mbt 3 refuses one given as `target_dd`. `[source: mbt]`
- A product already released under `LINKLIB` needs the card `//HMASMP.LINKLIB DD DSN=<its
  library>` in every later SYSMOD and RESTORE job.
- After any such run, list the members of the product library and of `SYS1.LINKLIB`. The
  return code shows nothing (MVS-SMP-0007).

## Not measured

PTFs (only USERMODs); a real re-link through JCLIN; several modules or aliases; APPLY of the
follow-up through `SMPACC`.

Container results, not stand results.
