---
id: MVS-TSO-0012
title: Wally ISPF 2.2 — a dynamic area gets its colour row by row, intensity carries across rows, and a shadow variable had no effect
status: tested
platform: [mvs38j]
sources:
  - "Measurements of 2026-11-06 (MVS/CE, Wally ISPF V2.2.000) and 2026-11-09 (long-lived MVS 3.8j test system, 3278 model 2), 3270 data stream decoded with `mbt test --tso -v`, recorded in the capture notes of those dates; probes not committed"
  - "mvslovers/sdsf issue #25, points 2, 5 and 6, status 2026-12-15: reproduced"
  - "mvslovers/sdsf (commit fbe3868), ispplib/isflist, src/isfisp.c (the replies in high intensity) and internals/pitfalls.md; issue #82 (shadow variable in ISPF's own panels)"
verified_on: 2026-12-15
applies_to: [sdsf]
tags: [ispf, wally, dynamic-area, colour, color, intensity, shadow-variable, attribute, sa-order, "3270"]
related: [MVS-TSO-0011, MVS-TSO-0013, MVS-TSO-0015]
---

## The claims

- ISPF writes `SA` orders at the start of **every row** that has no attribute of its own.
  Without `COLOR()` on the area the colour is that of the **last field before the area**,
  not that of an attribute in an earlier row of the area. `[tested]`
- With `# AREA(DYNAMIC) ... COLOR(BLUE)` every such row gets the area's colour (`SA 42 F1`).
  `[tested]`
- The field attribute (intensity, protection) **does carry** across rows. The colour does
  not. `[tested]`
- A shadow variable, in the form measured, is accepted and has no effect. `[tested]`

So in an area with `COLOR()`, a row has another colour only if an attribute byte stands
**in that row**. It takes one column: the row's text moves by one position or loses a
character. `[tested]`

## Colour is per row

Area without `COLOR()`: rows came with `SA 41 00`, `SA 42 F2`, the red of the last field
before the area. An attribute in the first row (`SF 60`, then `SA 42 F1`) changed that row
only, the next came with `F2` again. `INTENS(LOW)` on the area's attribute did not change
the stream (seen 2026-11-06, not re-checked).

## Intensity carries, colour does not

Attributes `05` low/blue and `07` high/white (`TYPE(DATAOUT)`), area with `COLOR(BLUE)`.
The program put `07` into the last column of the row before the first white row and `05`
into the last column of the last white row:

```
end of the row before    SF E8, SA 42 F7      attribute sent: high, white
start of the next row    SBA, SA 41 00, SA 42 F1
```

The rows up to the `05` are **bright blue, not white**. Use this to change the intensity
of a run of rows with one attribute that costs no column in them.

The attribute byte's own cell keeps the colour of the old field: ISPF sends the colour
orders after it. `[tested]`

## The shadow variable

Body `#ISFBUF,ISFSHD ... #` (area variable, comma, shadow variable), in `)ATTR`
`Z TYPE(CHAR) COLOR(WHITE) INTENS(HIGH)`, the shadow variable `VDEFINE`d with the area's
length and holding `Z` for the rows to be white. `DISPLAY` returned 0 and the rows came
with `SA 41 00`, `SA 42 F1` and nothing else.

This says nothing about other forms: ISPF's own Review browse panels are reported to use
a shadow variable for their area (sdsf#82). How they define it was not examined.

## Elsewhere

A user reports that IBM ISPF 2.3 does not accept `COLOR` on `AREA(DYNAMIC)` (sdsf#84,
not checked). Treat the area-wide `COLOR()` as a Wally ISPF solution.
