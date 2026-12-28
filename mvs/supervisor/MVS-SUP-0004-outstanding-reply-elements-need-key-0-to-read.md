---
id: MVS-SUP-0004
title: Outstanding replies — the UCM is readable in key 8, the OREs behind UCMRPYQ are not; copy them in key 0
status: tested
platform: [mvs38j]
sources:
  - "Measurement of 2026-11-09 on a long-lived MVS 3.8j test system (RAKF 2.0.0), jobs ZSPR JOB02642 (S0C4), JOB02644 and JOB02649 (copy in key 0), probe program not committed; recorded in the capture note of that date"
  - "mvslovers/sdsf (commit fbe3868), src/isfst.c wtor_read, test/tso/wtor.lua, tools/isfwtor.c"
  - "mvslovers/maclib370 (commit 64d19aa), amodgen/IEECUCM, IHAORE, IHAWQE macros; mvslovers/libc370 include/ibm/mvs/cvt.h, ieecucm.h and src/mvs/wto/wtor.c"
verified_on: 2026-11-09
applies_to: [sdsf, libc370]
tags: [ucm, ore, wqe, wtor, reply-queue, ucmrpyq, ucmrqnr, key-0, s0c4, fetch-protection, cvtcucb]
related: [MVS-SUP-0002]
---

## The claim

A problem-state program in key 8 can read the UCM, including the anchor of the reply
queue, but **its first fetch of an ORE abends S0C4** (`INTC 0004`, protection). The same
program in key 0 copies the ORE and its WQE. `[tested]`

That the ORE storage is fetch-protected is the reading of that result `[inferred]`; the
storage key of the OREs was not displayed. Whether a WQE alone is readable in key 8 was
not tested.

## The chain

```
PSA+X'10'   CVT
CVT+X'64'   CVTCUCB   -> UCM
UCM+X'1C'   UCMRPYQ   -> first ORE
UCM+X'38'   UCMRQNR      halfword, number of OREs
```

| ORE offset | Field | Content |
|---|---|---|
| +0 | `ORELKP` | next ORE |
| +4 | `OREID` | reply id, 2 EBCDIC digits |
| +7 | `OREXC` | buffer flags; `X'20'` (`OREBUFC`) = to be deleted |
| +12 | `OREWQE` | address of the WQE |

`ORESIZE` (OS/VS2) is 32. `[source: IHAORE]`

| WQE offset | Field | Content |
|---|---|---|
| +13 | `WQETS` | time stamp, 8 |
| +22 | `WQEJOBNM` | job name put in by the subsystem, 8 (`JOB 2636`) |
| +31 | `WQETXT` | text, 128 |
| +172 | `WQEMCSF1` | `X'80'` = routing and descriptor codes present |
| +176 | `WQEROUT` | routing codes, 2 |
| +182 | `WQERPYID` | reply id, 2 |
| +184 | `WQEDESCD` | descriptor codes, 2 |

The dump of a copied WQE matched this `IHAWQE` layout field for field. `[tested]`

Measured addresses, for orientation only: UCM at `03E530`, first ORE at `9F2020`; the
failing PSW was `078D2000 00095BD2` with R2 = `009F2020`.

## Copying it safely

- Everything written in key 0 is storage obtained in key 8 before the switch. Storage
  got in key 0 is key-0 storage, which the program in key 8 can neither store into nor
  free ([[MVS-SUP-0002]]).
- There is no lock on the chain. sdsf stops at `UCMRQNR` + 4, at a fixed maximum, and at
  any pointer that is zero, not on a fullword or not below 16 MB; it skips OREs with
  `OREBUFC`. `[source: wtor_read]`
- The switch needs authorization first. At the time sdsf authorized through SVC 244;
  for a user without READ on `FACILITY SVC244` it showed `REPLIES NOT READABLE`. Whether
  the authorization or the key switch failed was not told apart. `[tested]`

## Test trap

A WTOR issued through libc370 `wtorf()` cannot be used to test a filter by routing
code: its WQE held `WQEROUT` = `X'FFFF'` and descriptor `X'0200'`. `[tested]` The
parameter list libc370 builds sets no MCS flags and no codes `[source: wtor.c]`.
