# GETMAIN in subpool 0 returned old contents only from a free area without a whole page

Measured 2026-12-26 on MVS 3.8j, **only on MVS/CE, with one storage layout**, while writing the test
for mvslovers/libc370#933.

## The measurement

A block of storage was filled with `X'FE'`, one area was freed out of it (subpool 0), and an area of
the same size was requested again. The word checked is at offset `X'94'` of that area.

| Request | Freed area reused | Word at `X'94'` |
|---|---|---|
| 4096 to 8000 bytes | yes | `FEFEFEFE` |
| 8128, 8200, 12288, 65592, 262328 bytes | no, new pages | `00000000` |

The committed test (`test/mvs/tstcrtex.c` in mvslovers/libc370) uses the 6192-byte case: a
32-page block, and the freed area starts 64 bytes into it. Storage below and above the free area
stays allocated, which keeps the pages in storage.

## Reading (inferred from the values, not read in supervisor code or a manual)

`FREEMAIN` gives back every whole page inside the freed area, and such a page reads as zero the next
time it is used. Old contents therefore survived only in a free area that contains no whole page.

## Why it matters

- `GETMAIN` does not promise zeros, but a test with large areas can see zeros every time and hide an
  uninitialised word. The fault of libc370#933 (`ABEND S328` at program start) needed a small stack
  area (below 8K) here. With the default stack of 256K, and with 64K, the area was new pages in
  every layout tried.
- A test for uninitialised storage should therefore prepare a free area without a whole page, fill
  it first, and check that the next `GETMAIN` really returns it.

Related: MVS-SUP-0003 (reading a freed 36,864-byte subpool 1 area, which covers whole pages, abends
S0C4). It leaves smaller sizes open; this note does not measure reading after `FREEMAIN`.

## Sources

- The table: https://github.com/mvslovers/libc370/issues/933#issuecomment-8095606520
- The test and the fix: https://github.com/mvslovers/libc370/pull/934 (fix released in LIBC/370
  2.30.1)

## Not measured

- TK5 or any other system.
- Other layouts, and subpools other than 0. The values are not a proof that no other way to old
  contents in new storage exists.
- Sizes between 8000 and 8128 bytes.
- The committed test covers only the 6192-byte case. The series over the other sizes is recorded in
  the issue comment only.
