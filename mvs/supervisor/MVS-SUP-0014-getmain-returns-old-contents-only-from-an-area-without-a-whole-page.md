---
id: MVS-SUP-0014
title: GETMAIN in subpool 0 returned old contents only from a freed area without a whole page — a test with large areas can hide an uninitialised word
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#933, comment of 2026-12-26 with the size table (issuecomment-8095606520), MVS/CE, one storage layout"
  - "PR mvslovers/libc370#934 and test/mvs/tstcrtex.c (the 6192-byte case); released in libc370 2.30.1 (tag v2.30.1 contains the merge)"
verified_on: 2026-12-26
applies_to: [libc370]
tags: [getmain, freemain, subpool-0, uninitialised-storage, zero-pages, testing, extract, s328, crt0, stklen]
related: [MVS-SUP-0003, MVS-SUP-0002]
---

## The measurement

A block was filled with `X'FE'`, one area was freed out of it (subpool 0), and an area
of the same size was requested again. The word at offset `X'94'` of the new area:

| Request | Freed area handed out again | Word at `X'94'` |
|---|---|---|
| 4096 to 8000 bytes | yes | `FEFEFEFE` |
| 8128, 8200, 12288, 65592, 262328 bytes | no, new pages | `00000000` |

`[tested]`

## Reading

The sizes that got old contents are those whose freed area contained no whole 4K page.
The explanation offered with the measurement is that FREEMAIN gives back every whole
page inside a freed area, and that such a page reads as zero the next time it is used.
`[inferred]` The table does not show that part: for the larger sizes the freed area was
not handed out again at all, so no released page was read.

## Why it matters

`GETMAIN` does not promise zeros. A test with large areas can see zeros every time and
hide an uninitialised word.

The case: `@@CRT0` of libc370 before 2.30.1 issued `EXTRACT` through the execute form
without a TCB operand. The macro then does not store the TCB word of the parameter list,
which lay in the stack area, and a non-zero word ends in **S328** at program start.
It reproduced with a stack area of 6192 bytes. With the default 256K stack, and with
64K, the area was new pages in every layout tried. Fixed in 2.30.1; a program picks the
fix up when it is linked again. `[tested]`

**To test for uninitialised storage:** prepare a free area without a whole page, keep
the storage around it allocated, fill it first, and check that the next `GETMAIN` of
that size really returns it and that the word is not zero.

## Not measured

- TK5 or any other system, other layouts, subpools other than 0.
- Sizes between 8000 and 8128 bytes.
- The committed test covers only the 6192-byte case; the series over the other sizes is
  recorded in the issue comment only.
- That no other way exists to old contents in new storage.

Reading a freed area without a new GETMAIN is a different question, see
**MVS-SUP-0003**.
