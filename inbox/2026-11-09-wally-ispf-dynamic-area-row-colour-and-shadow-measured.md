# Wally ISPF: every row of a dynamic area gets the area's colour; a shadow variable is ignored

Date: 2026-11-09. System: a long-lived MVS 3.8j test system with Wally McLaughlin's ISPF (the one of the 2026-11-06 note). Addition to `2026-11-06-wally-ispf-dynamic-area-attributes-measured.md`. Found while trying to show some rows of a dynamic area in white (the outstanding replies at the end of the log) while the area is blue. Measured by decoding the 3270 data stream (`mbt test --tso -v`), 3278 model 2.

## Setup

Panel with `# AREA(DYNAMIC) EXTEND(ON) SCROLL(ON) COLOR(BLUE)` and attribute bytes defined in `)ATTR` as `TYPE(DATAOUT)`: `05` low/blue, `07` high/white. The program fills the area variable; the rows to be white are whole rows inside it.

## 1. An attribute in the last column of the row before: intensity carries over, colour does not

The program put `07` into the last column of the row before the first white row, and `05` into the last column of the last white row.

- The stream holds, at the end of the row before: `SF E8` (high intensity) and `SA 42 F7` (white): the attribute is sent, as the 2026-11-06 note says.
- The next row starts with `SBA` and `SA 41 00`, `SA 42 F1`: ISPF sets the area's colour (blue) at the start of every row, whatever came before. The text of the row is blue.
- No new field attribute follows until the `05` at the end of the last white row, so the rows in between keep the high intensity of `SF E8`: bright blue, not white.

So across rows the field attribute (intensity, protection) holds, the colour does not: ISPF gives the colour per row as a character attribute (`SA 42`), which overrides the field's.

## 2. A shadow variable is accepted and ignored

Panel body `#ISFBUF,ISFSHD ... #` (area variable, comma, shadow variable, as in IBM's ISPF), an attribute `Z TYPE(CHAR) COLOR(WHITE) INTENS(HIGH)` in `)ATTR`, the shadow variable `VDEFINE`d with the length of the area and filled with `Z` for the white rows, blank elsewhere.

- `DISPLAY` returned 0, the panel showed normally.
- The white rows came with `SA 41 00`, `SA 42 F1` at their start and no other attribute: the shadow variable had no effect.

## Consequence

In a Wally ISPF dynamic area with `COLOR()` on the area, a row has another colour only if an attribute byte stands **in that row**; it takes one column, so the row's text moves by one position or loses its first character. Intensity alone can be changed for a run of rows with one attribute at the end of the row before.

Not tried: an area without `COLOR()` (the 2026-11-06 note: rows then get the colour of the last field before the area, again per row).

## Source

Project `sdsf`, probe builds on 2026-11-09, not committed.
