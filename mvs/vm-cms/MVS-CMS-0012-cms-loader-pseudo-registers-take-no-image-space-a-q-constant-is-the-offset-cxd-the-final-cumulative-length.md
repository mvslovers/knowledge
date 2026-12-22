---
id: MVS-CMS-0012
title: CMS loader pseudo-registers take no image space — a Q-constant is the offset, CXD the final cumulative length of all decks, and a later larger definition of a PR enlarges it in place so the PRs after it overlap
status: tested
platform: [vm370]
sources:
  - "cc370 PR #990 (merge commit 957b63d), internals/cms-module-format.md section 5 (header field PRHOLD), section 7 ('Pseudo-registers') and section 15.2: the probes pr/r1 to r3 under ld370/tests/cms/fixtures/probes/ (decks q1, q2 in fixtures/pr/), image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; container results, not stand results"
  - "Checked on 2026-12-22 against the committed logs, LOAD MAPs and MODULE records of those probes at that commit (header, image and loader table decoded); the guest runs were not repeated"
verified_on: 2026-12-02
applies_to: [cc370, ld370]
tags: [vm370, cms, load, pseudo-register, dxd, cxd, q-constant, prhold, loader-table, module]
related: [MVS-CMS-0010]
---

## The claim

A pseudo-register (PR, ESD type 6; from `DXD`, a Q-constant `Q(name)` or `CXD`) takes
**no space in the image**. The loader keeps it in the loader table (the last record of
the MODULE) and in the header halfword `PRHOLD` (header +36). `[tested]`

- Table entry: a **zero name** (all 8 bytes `X'00'`, not blanks), `REFLG1 00`, `REFINFO`
  = the length of the PR, value word = its **offset** in the PR area (not an address),
  `REFLG2 00`. The entry is made by the first ESD item that names the PR. The offsets
  are handed out in that order, each rounded up to the alignment of the PR. `[tested]`
- A Q-constant in the image is the PR's offset. A `CXD` constant in the image is the
  cumulative length of the PR area. Both are written as such, there is no table lookup at
  run time. `CXD` gets one more zero-named entry, after the ESD items of the deck whose
  RLD items first carry a `CXD`. Its value word is the cumulative length. `[tested]`
- The `CXD` value (in every deck, and `PRHOLD`) is the cumulative length **after the
  whole load**, not at the end of its own deck. `Q1` alone has `CXD = X'18'`, but when
  `Q2` is loaded behind it, the `CXD` word in `Q1`'s image is `X'1D'`. `[tested]`
- A PR defined again with a greater length keeps its offset and gets the greater length.
  The PRs that were handed out after it are **not moved**. In `r3` the enlarged `PRB`
  (offset 0, length 16) therefore overlaps `PRC` (offset 8, length 5). A shorter second
  definition changes nothing (`r2`). `[tested]` The overlap shows in the table and the
  map. No program that uses it was run.

## Evidence

`Q1`: `PRA DXD F`, `PRB DXD 2D`, `DC Q(PRA)`, `DC Q(PRB)`, `CXD`. `Q2`: `PRB DXD D`,
`PRC DXD CL5`, `DC Q(PRB)`, `DC Q(PRC)`, `CXD`.

```
r1  load Q1             PR map:  PRB 008 len 0010 / PRA 000 len 0004 / PR CUMULATIVE LENGTH - 0018      PRHOLD 0018
    image of Q1:        Q(PRA)=00000000  Q(PRB)=00000008  CXD=00000018
    table (file order, reverse of definition):  (zero name) len 0 val 18 [the CXD] / (zero) len 10 val 08 [PRB] / (zero) len 4 val 00 [PRA] / Q1 / SYSREF / NUCON
r2  load Q1 Q2          PR map:  PRB 008 len 0010 / PRA 000 len 0004 / PRC 018 len 0005 / PR CUMULATIVE LENGTH - 001D      PRHOLD 001D
    image of Q1:        Q(PRA)=0  Q(PRB)=8  CXD=0000001D       (not 18)
    image of Q2:        Q(PRB)=00000008  Q(PRC)=00000018  CXD=0000001D
    PRB: 2D from Q1 stays 16 bytes, the D of Q2 changes nothing. Only one CXD entry (value 1D), at the place of Q1's.
r3  load Q2 Q1          PR map:  PRB 000 len 0010 / PRA 010 len 0004 / PRC 008 len 0005 / PR CUMULATIVE LENGTH - 0014      PRHOLD 0014
    image of Q2:        Q(PRB)=0  Q(PRC)=8  CXD=00000014
    image of Q1:        Q(PRA)=00000010  Q(PRB)=0  CXD=00000014
    table (file order, reverse): (zero) len 4 val 10 [PRA] / Q1 / (zero) len 0 val 14 [CXD] / (zero) len 5 val 08 [PRC] / (zero) len 10 val 00 [PRB] / Q2 / SYSREF / NUCON
```

In `r3` `PRB` was first defined as `D` (8 bytes, offset 0) and `PRC` took offset 8. Then
`Q1` enlarged `PRB` to 16 bytes, so the ranges 0 to 15 and 8 to 12 overlap. `PRA`
(4 bytes, word aligned) was handed out at 16.

For comparison, the entry of a section: `Q1` (`SD`) has `REFLG1 00`, `REFINFO` = its load
address (`MVS-CMS-0010`), value = its address, `REFLG2 X'02'`.

## Related

- `ld370 --cms-module` writes this layout. `internals/cms-module-format.md` section 17
  lists that only the pair `PRB 2D` and `D` was measured for overlapping lengths.
- The table entry of a section and the placement of CSECTs: `MVS-CMS-0010`.

## Not verified

No program that uses the overlapped `PRB` and `PRC` was run, so what a program sees there
was not measured. The alignment byte of an ESD item above 8 (`DXD` with `CL16`-style
alignment), an unresolved PR or Q-constant, and a PR that is first named by an RLD item
were not measured. Only the pair of decks above was tried for different lengths of the
same PR.
