---
id: MVS-TSO-0011
title: Wally ISPF 2.2 — an attribute in the last column of a panel body line is lost when the line has an expand pair; in a dynamic area it is sent
status: tested
platform: [mvs38j]
sources:
  - "Measurement of 2026-11-06 on MVS/CE with Wally ISPF V2.2.000 (3270 data stream decoded with `mbt test --tso -v`), recorded in the capture note of that date; probe and trace not kept"
  - "mvslovers/sdsf issue #25, point 1, status 2026-12-15: reproduced on MVS/CE and TK5, and the cause narrowed to the expand pair"
  - "mvslovers/sdsf (commit fbe3868), src/isfisp.c (comment at list_display) and ispplib/isflist; issue #25 point 15 and issue #82 (the invalid extended attribute)"
verified_on: 2026-12-15
applies_to: [sdsf]
tags: [ispf, wally, panel, attribute, expand, dynamic-area, "3270", data-stream, prog753]
related: [MVS-TSO-0012, MVS-TSO-0015]
---

## The claim

With an expand pair in the line (`/ /` under `EXPAND(//)`), an attribute character in
the **last column** of a panel body line is not sent. Without the pair it is sent.
`[tested]`

An attribute byte in the last position of a row **inside an `AREA(DYNAMIC)`** is sent.
`[tested]`

## The measurement

Panel line, 80 wide, `+` in the last column:

```
%COMMAND INPUT ===>_ISFCMD      / /%SCROLL ===>~ISFS+
```

The stream held `SF` at 1,0, 1,19, 1,62 and 1,74 (row, column, from 0) and none at 1,79.
The result was the same with the last character defined as `TYPE(DATAOUT)` and as
`TYPE(OUTPUT)`. The first run read this as "an attribute at the end of a body line is
not sent"; the check of 2026-12-15 showed that it is the expand pair.

## What it does to a dynamic area below

If the rows of an area on the next line carry no attribute of their own, the input
field of the line above runs on over them: typing past the scroll field landed in the
first row of the area, and the rows had that field's high intensity (`SF C8`).
`[tested]`

## The way round

Make the line that must end in an attribute part of the area. With the command row in
the area and an attribute byte in its last position the stream holds `SF 60` at 1,79;
the rows below are protected, low intensity and keep all 80 columns. `[tested]` The
program then fills and reads the fields of that row itself (MVS-TSO-0015). Not checked:
whether ISPF's own commands such as `SPLIT` still work when the panel has no ordinary
input field for the command line.

Dropping the expand pair from the line is the other way, where the layout allows it
(not tried with a dynamic area below).

## A second trap at the end of an area row

Do not end the body line of a dynamic area with the area's attribute character
(`#ISFBUF ---...---#`). ISPF then sends `SA X'41'=X'40'` three columns before it.
X'40' is not a defined extended-highlighting value. x3270 and wc3270 ignore it, IBM
Personal Communications stops with `X PROG753` and shows only the title. End the row
in a plain character. `[tested]` (sdsf#82, decoded data stream; the PROG753 is the user
report in that issue, not reproduced with that emulator.)

The same pair is reported for ISPF's default attribute characters `+` and `%` when
`)ATTR` does not define them (sdsf#25, point 15).
