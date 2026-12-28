---
id: MVS-TSO-0015
title: Wally ISPF 2.2 — a dynamic area fills the screen and returns typed input and cursor position, but only one per panel
status: tested
platform: [mvs38j]
sources:
  - "Measurement of 2026-11-06 on MVS/CE with Wally ISPF V2.2.000, 3278 model 2 and a larger screen, program under `SELECT PGM() NEWAPPL()`, recorded in the capture note of that date; probe not committed"
  - "mvslovers/sdsf (commit fbe3868), ispplib/isflist and src/isfisp.c (VDEFINE of the area, .CURSOR / .CSRPOS, reading fields back from the area)"
  - "mvslovers/sdsf issue #25, point 3, status 2026-12-15: two areas give RC 20, reproduced on MVS/CE and TK5"
verified_on: 2026-12-15
applies_to: [sdsf]
tags: [ispf, wally, dynamic-area, lvline, datain, vdefine, csrpos, rc-20, panel]
related: [MVS-TSO-0011, MVS-TSO-0012, MVS-TSO-0014]
---

## What works

`[tested]`

- `AREA(DYNAMIC) EXTEND(ON) SCROLL(ON)` fills the screen. `LVLINE` gave 22 on 24 lines
  with the area starting on line 3.
- The area works on a larger screen: 40 lines of data on a 43-line terminal.
- `VDEFINE` of a buffer of width times rows is enough for the area variable.
- Bytes typed into `TYPE(DATAIN)` fields inside the area come back in the variable, at
  their positions.
- `.CURSOR` and `.CSRPOS` return the field and the position, inside the area too. The
  cursor is set the same way: `.CURSOR` on the area and `.CSRPOS`.

## Only one area

One single-row area in a panel displays. **A second `AREA(DYNAMIC)` gives `DISPLAY` RC 20**
(`ISPF SERVICE ERROR DISPLAY`). `[tested]` A command row that needs to be in an area
(MVS-TSO-0011) therefore has to be a row of the one area, not an area of its own.

Attributes, colour and the size limit of the data stream: MVS-TSO-0011, MVS-TSO-0012,
MVS-TSO-0013.
