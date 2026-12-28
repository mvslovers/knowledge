---
id: MVS-SEC-0014
title: install_rakf.jcl of RAKF 2.0.0 runs on Jay Moseley's V8 unchanged — several steps end RC 12 by design, it replaces V8's JLM0003, and it needs BREXX.CURRENT.RXLIB
status: tested
platform: [mvs38j]
sources:
  - "Jay Moseley V8 sysgen (August 2025), Hercules 4.10.0.11800, 2026-11-14/15: RAKFINST; build logs not kept, the note is the record of the run. Measured asset sha256 5918e165..."
  - "mvslovers/RAKF release v2.0.0, install_rakf.jcl as re-uploaded 2026-11-17 (sha256 8a583a9152e86fa43932997fd270a31e6c3d161e5c7f8446cf2bf3057160ed52): step names, REJECT/RESTORE statements, JLM0003 MCS, RXLIB DDs, read 2026-12-28"
  - "Jay Moseley usermods.het member IKJEFTE2 (his JLM0003 command table); mvslovers/RAKF#55; MVS-sysgen/sysgen jcl/brexx.jcl (the alias BREXX.CURRENT.RXLIB)"
verified_on: 2026-11-15
verified_platforms: ["Jay Moseley installMVS V8"]
applies_to: [mvs-docker, libc370]
tags: [rakf, rakf-2.0.0, install, jlm0003, ikjefte2, sysgen, v8, ebcdic-reader, hma2452, hma2462, brexx]
related: [MVS-SEC-0011, MVS-SEC-0015, MVS-SMP-0023]
---

The published v2.0.0 asset was replaced on 2026-11-17, after the run; later releases (2.1.x)
exist. The statements below are about 2.0.0.

## The claims

- **The job is one job (`RAKFINST`) in 80-byte EBCDIC records**; step `SHADLOAD` carries the
  salted password hashes as binary cards, so it has to go through a reader in EBCDIC mode
  (Hercules `3505 ... sockdev ... ebcdic`). Sent so through device 01A it ran unchanged.
  `[tested]`
- **Non-zero step codes that a V8 system produces** `[tested]`:

  | Step | RC | Why |
  |---|---|---|
  | `DELETE`, `APPLYR` | 08, 04 | the job's own expectations |
  | `RAK00014`, `RAK00013`, `ZJW00031`, `RESTORE`, `RECEIVE` | 12 | each first REJECTs or RESTOREs something V8 never had (`HMA2452`, `HMA2462`), then receives (`HMA3930`) and applies in the same or next step |
  | `ZJW00032` | 04 | |

  All others 00. Judge the run by `LIST CDS` after the IPL with CLPA: `TRKF200 REC APP ACC`;
  `RAK0001`, `ZJW0003 REWORK(20260828)`, `JLM0003 REWORK(20261008)` applied.
- **V8's own `JLM0003` (TSO authorized command table `IKJEFTE2`) is replaced.** Step `RESTORE`
  does `RESTORE S(NJE0001,JLM0003)`: `NJE0001` is not on V8 (`HMA2452`), V8's `JLM0003` is
  restored, then RAKF's `JLM0003` (`SUP(NJE0001)`) is received and applied. `[tested]` RAKF's
  table holds every name of V8's table plus `BREXX`, `CDSCB`, `LISTP`, `LISTUSER`, `LU`,
  `NJE38`, `RECEIVE`, `RECV`, `REXX`, `RPFV`, `RX`, `TRANSMIT`, `XMIT`. `[source]`
- **Four steps run `PGM=BREXX` with `RXLIB DD DSN=BREXX.CURRENT.RXLIB`** (`EXECSORT`,
  `EXECCAT`, `EXECCAT2`, `EXEC`). `[source]` That name is an alias MVS/CE defines for its
  BREXX 2.5.3; BREXX/370 3.x does not define it (RAKF#55, later releases use `BREXX.RXLIB`).
  On V8 the run defined `BREXX.CURRENT.RXLIB` for `BREXX.RXLIB` first. `[tested]`

The CLPA IPL and what happens before it: MVS-SEC-0011.
