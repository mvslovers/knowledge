# Wally ISPF: a screen's 3270 data stream is cut at 3584 bytes

Date: 2026-11-10. System: a long-lived MVS 3.8j test system with Wally ISPF 2.2, 3278 model 2 (24x80). Found while colouring the overtype fields of the SDSF clone (project `sdsf`, issue #33 item 4).

## Finding

Wally ISPF sends at most **3584 bytes (X'E00')** of real data in one write to the terminal. What the panel needs beyond that goes out as **null bytes**. The nulls overwrite the start of the screen, so the first line (title) disappears, and the last rows are cut off. The limit is on the length of the data stream, not on the number of fields.

## Measurement

- The O panel of the SDSF clone (`AREA(DYNAMIC)`, 21 data rows) with a temporary probe command that put n extra attribute bytes into every data row. Data stream read with `mbt test --tso -v` (TN3270 trace).
- Write sizes as n grew: 3057, 3267, 3477 bytes: complete, screen correct. 3687 bytes: real data up to byte 3584, then 103 nulls; title gone, last row cut. 3857 bytes: data up to 3584, 273 nulls.
- Each colour change inside a dynamic area cost about 10 bytes of data stream here (an SF order plus `SA` orders for the colour), about 210 bytes per extra attribute over 21 rows.

## Consequences

- A busy screen (many colour changes, input fields, a big area) reaches the limit long before 24x80 characters are on it.
- Workaround in the SDSF clone: one attribute for each run of fields of the same colour (commit `b867e6f`, comment in `src/isfpan.c`).
- Not measured: whether a larger terminal (model 3/4/5 or oversize) has a larger buffer or the same 3584 bytes.

## Source

Project `sdsf`, issue #33 (item 4), commit `71ee4c2` (comment in `isfpan.c`); probe code not committed.
