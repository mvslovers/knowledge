# Wally ISPF: PF5 comes back as ZVERB RFIND, the command field stays empty

Date: 2026-11-08. System: a long-lived MVS 3.8j test system (with Wally McLaughlin's ISPF; the version was not read again for this, see the note of 2026-11-06 on dynamic areas for the one measured then). Found while adding FIND and Repeat-FIND to an ISPF dialog in C.

Addition to `2026-11-06-wally-ispf-dynamic-area-attributes-measured.md`, same setup: a program started with `SELECT PGM() NEWAPPL()`, no command table of its own in `ISPTLIB`, a panel whose command row lives inside an `AREA(DYNAMIC)`.

## Measurement

A probe build put `ZVERB` (`VCOPY`) and the first 20 characters of the command field into the title line after every `DISPLAY`. Driven over TN3270 with `mbt test --tso`, read from the screen text:

- PF5 with an empty command line: `ZVERB` = `RFIND`, the command field empty, `DISPLAY` RC 0.
- So PF5 reaches the program as a verb like PF7/PF8/PF10/PF11 (`UP`, `DOWN`, `LEFT`, `RIGHT`). A dialog gets Repeat-FIND without a command table and without `SETVERB`.

Not checked: what the command field holds when text was typed before PF5 (the probe's line was overwritten by the program's own message), and the data stream.

## Use

The dialog checks `ZVERB` for `RFIND` after `DISPLAY` and repeats its last search; the command line is left as it is.

## Source

Project `sdsf`: the probe was a local build on 2026-11-08 and was not committed; FIND and Repeat-FIND that rely on it are commit `7214f2e`, the test `test/tso/find.lua` presses PF5 and passed on the test system.
