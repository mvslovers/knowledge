---
id: MVS-TSO-0014
title: Wally ISPF 2.2 — the scroll keys and PF5 reach a SELECT PGM dialog as ZVERB UP, DOWN, LEFT, RIGHT, RFIND, without a command table
status: tested
platform: [mvs38j]
sources:
  - "Measurements of 2026-11-06 (MVS/CE, Wally ISPF V2.2.000) and 2026-11-08 (long-lived MVS 3.8j test system), driven over TN3270 with mbt's TSO test driver, recorded in the capture notes of those dates; probe builds not committed"
  - "mvslovers/sdsf (commit fbe3868), src/isfisp.c (ZVERB handling, list_display) and test/tso/find.lua (PF5)"
  - "mvslovers/sdsf issue #25, point 8, status 2026-12-15: ZSCROLLA and ZSCROLLN reproduced"
verified_on: 2026-12-15
applies_to: [sdsf]
tags: [ispf, wally, zverb, rfind, pf-keys, pf5, scroll, zscrolla, zscrolln, zscroll, dialog]
related: [MVS-TSO-0008, MVS-TSO-0009, MVS-TSO-0015]
---

## The claim

A program started with `SELECT PGM() NEWAPPL()`, with no command table of its own in
`ISPTLIB`, gets the scroll keys and Repeat-FIND as verbs. It needs neither a command
table nor `SETVERB`. `[tested]`

Read `ZVERB` with `VCOPY` after `DISPLAY`:

| Key | DISPLAY RC | ZVERB |
|---|---|---|
| PF5 | 0 | `RFIND` |
| PF7 / PF8 | 0 | `UP` / `DOWN` |
| PF10 / PF11 | 0 | `LEFT` / `RIGHT` |
| Enter | 0 | blank |
| PF3 | 8 | not reliable, see MVS-TSO-0008 |

These are the default key settings. The keys belong to the application
(MVS-TSO-0009).

## PF5

With an empty command line, PF5 gave `ZVERB` = `RFIND` and an empty command field.
`[tested]` What the field holds when text was typed before PF5 was not measured. sdsf
repeats the search only when the field is blank and otherwise runs what is in it.
`[source: isfisp.c]`

## The scroll amount is the dialog's job

After PF8 with `HALF` typed into the panel's scroll field, `ZSCROLL` was `HALF`, but
`ZSCROLLA` stayed `PAGE` and `ZSCROLLN` `0024`. `[tested]` Read the scroll field and
work out the number of lines in the program.
