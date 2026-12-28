---
id: MVS-TSO-0013
title: Wally ISPF 2.2 — on a 24x80 screen the data stream of one write is cut at 3584 bytes, the rest goes out as nulls
status: tested
platform: [mvs38j]
sources:
  - "Measurement of 2026-11-10 on a long-lived MVS 3.8j test system with Wally ISPF 2.2, 3278 model 2 (TN3270 trace of `mbt test --tso -v`, probe code not committed), recorded in the capture note of that date"
  - "mvslovers/sdsf issue #25, point 4, status 2026-12-15: reproduced on 24x80; not cut on 80x43 and 132x27"
  - "mvslovers/sdsf (commit fbe3868), src/isfpan.c read_i (comment on one attribute per run)"
verified_on: 2026-12-15
applies_to: [sdsf]
tags: [ispf, wally, data-stream, "3270", "3584", dynamic-area, screen, limit, truncation]
related: [MVS-TSO-0012]
---

## The claim

On a 24x80 screen Wally ISPF sends at most **3584 bytes (X'E00')** of real data in one
write. What the panel needs beyond that goes out as **null bytes**, which overwrite the
start of the screen: the title line disappears and the last rows are cut off. The limit is
on the length of the data stream, not on the number of fields. `[tested]`

## The measurement

A list panel with an `AREA(DYNAMIC)` of 21 data rows, and a probe that put n extra
attribute bytes into every data row:

| Write (bytes) | Screen |
|---|---|
| 3057, 3267, 3477 | complete |
| 3687 | data up to byte 3584, then 103 nulls; title gone, last row cut |
| 3857 | data up to byte 3584, then 273 nulls |

Re-run on 2026-12-15: 3543 bytes arrived whole, 3763 had nulls from byte 3584.

**Larger screens were not cut**: 6133 bytes on 80x43 and 7223 bytes on 132x27 arrived
whole (sdsf#25). Why the limit differs was not examined.

## Consequence

Each colour change inside a dynamic area cost about 10 bytes here (an `SF` order plus
`SA` orders), about 210 bytes for one more attribute in each of 21 rows. A screen with
many colour changes and input fields reaches the limit long before 24x80 characters are
on it.

Use one attribute for each run of fields of the same kind. The price: two adjacent input
fields under one attribute are one field to the terminal, and Tab stops once.
