---
id: ECO-0030
title: TK5 Update 5 ships NJE38 2.5.0 installed but not started — check an image with LISTCAT and LNKLST00, not with a dslevel listing
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/brexx370#328 (comment with the run of 2026-10-31): throwaway TK5 Update 5 container, IDCAMS LISTCAT, LNKLST00, S NJE38"
  - "mvslovers/brexx370 docs/books/ref/ext-nje.typ at v3.1.3 (the stock LNKLST00 of TK5 names NJE38.AUTHLIB)"
  - "MVS-sysgen/sysgen#65 (RECEIVE on an MVS/CE test system reports NJE38 2.3.0)"
verified_on: 2026-10-31
verified_platforms: ["TK5 Update 5"]
applies_to: [brexx370]
tags: [tk5, nje38, nje, netspool, lnklst, listcat, dslevel, mvsmf, mvs-ce]
related: [MVS-JES2-0001, ECO-0031]
---

## The claims

- **TK5 contains NJE38 v2.5.0.** `NJE38.NETSPOOL`, `NJE38.CONFIG`, `NJE38.MACLIB` and
  `NJE38.ASMSRC` are cataloged in `SYS1.UCAT.TSO`, and `LNKLST00` names `NJE38.AUTHLIB`.
  `[tested]`
- **It is not started by default**; `/S NJE38` starts it. `[tested]`
- **A data set listing through the mvsMF `dslevel` filter does not show these data sets.**
  `[tested]` That this is why they were missed earlier (MVS-JES2-0001) is `[inferred]`.
- **MVS/CE:** not re-measured. A statement in sysgen#65 says its `RECEIVE` reports NJE38
  2.3.0, so NJE38 is present there in some form. `[assumed]` for the data sets.

NJE38 has its own node name; this is not a JES2 node name (MVS-JES2-0001). A `LNKLST00` of
a particular system can differ from the stock one: check it.
