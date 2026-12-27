---
id: MVS-CMS-0010
title: CMS LOAD places each CSECT on the next doubleword in ESD order, whatever address the assembler gave it — REFINFO of the table entry is load address minus assembled address, REFNEG marks a negative factor
status: tested
platform: [vm370]
sources:
  - "cc370 PR #990 (merge commit 957b63d), internals/cms-module-format.md section 7 ('REFINFO and REFNEG of a section') and section 9 ('Placement'): the probes org/p1 to p4 under ld370/tests/cms/fixtures/probes/ (decks o1, o2, o3 in fixtures/org/), image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; container results, not stand results"
  - "Checked on 2026-12-22 against the committed logs, LOAD MAPs and MODULE records of those probes at that commit (header, image and loader table decoded); the guest runs were not repeated"
verified_on: 2026-12-02
applies_to: [cc370, ld370]
tags: [vm370, cms, load, module, csect, placement, refinfo, refneg, reflg2, loader-table, origin, genmod]
related: [MVS-CMS-0003, MVS-CMS-0012]
---

## The claim

- `LOAD` ignores the origin that the assembler gave a CSECT (`START 4096`,
  `START X'30000'`). The sections go to the user area (`X'20000'`, or the `ORIGIN`
  address) one after the other, **in the order of their ESD items** over the decks as
  they are read, each on the next doubleword. A CSECT assembled at `X'30000'` that
  comes first is loaded at `X'20000'`. `[tested]`
- The relocation factor of a section is `load address - assembled address`, modulo
  2^24. It is the 3-byte `REFINFO` field (table entry +9) of the section's entry.
  `REFLG2` (+16) is `X'02'` for a CSECT entry, and `X'03'` when the factor is negative
  (`REFNEG` = `X'01'`). `[tested]`
- An address constant of a name inside such a section is the **load address of the
  section plus the offset in the section**, counted from the section's assembled
  origin. `A(LBL1)` with `LBL1` 12 bytes into a section assembled at `X'1000'` and
  loaded at `X'20000'` is `X'2000C'`, not `X'100C'`. `[tested]`
- `LD` entries (`ENTRY` labels) have `REFINFO 0`. Their value word is the loaded
  address. `[tested]`
- The module has no gap where the assembler address was higher. The image is dense.
  `[tested]`

## Evidence

`O1 START 4096` (CSECTs `O1` and `O1B`, labels `LBL1` to `LBL3`), `O2 CSECT` (origin 0),
`O3 START X'30000'`.

```
p1  load O1 O2       map: O1 020000, LBL2 020014, O1B 020028, LBL3 020038, O2 020040, O2LBL 020048
p2  load O2 O1       map: O2 020000, O2LBL 020008, O1 020010, LBL2 020024, O1B 020038, LBL3 020048
p3  load O3          map: O3 020000, LBL5 020010
p4  load O2 O3 O1    map: O2 020000, O2LBL 020008, O3 020010, LBL5 020020, O1 020028, LBL2 02003C, O1B 020050, LBL3 020060
```

Table entries of the sections (name, `REFINFO`, value, `REFLG2`), decoded from the MODULE
records:

```
p1  O1  01F000  00020000  02          O1B  01F000  00020028  02          O2  020040  00020040  02
p3  O3  FF0000  00020000  03          LBL5   000000  00020010  00
p4  O3  FF0010  00020010  03          O1   01F028  00020028  02          O1B  01F028  00020050  02
```

`01F000` = `X'20000' - X'1000'`. `FF0000` = `X'20000' - X'30000'` = -`X'10000'` mod 2^24,
with `REFNEG`. In `p4` the sections are placed at other addresses (`O3` at `X'20010'`,
`O1` at `X'20028'`) and the factors follow.

Image words of `p1` (the A-constants of `O1`): `A(LBL1)` = `0002000C`, `A(O2LBL)` =
`00020048`, `V(O2)` = `00020040`. In `p2` (`O2` first) the constants of `O2` are
`A(O1)` = `00020010` and `A(LBL2+4)` = `00020028`: the same names at other addresses,
because the order of the decks changed.

## Where the sources differ

`internals/cms-module-format.md` section 7 prints the `REFINFO` of `O3` as `FFA000`. The
MODULE record of probe `p3` has `FF0000`, which is what the formula gives. The record is
the evidence used here.

## Related

- A MODULE is an absolute image that runs where it was loaded: `MVS-CMS-0003`.
- `ld370 --cms-module` lays out the sections in ESD order, each on a doubleword, and
  writes `REFINFO` and `REFNEG` this way (`internals/cms-module-format.md` section 15.2;
  section 7 has the entry layout). The entry of the load is the first TXT address, not
  the first CSECT (section 8).

## Not verified

Only the default origin `X'20000'` was used for these cases. `ORIGIN` with a section that
is not at 0 was not probed. A section assembled above the load address together with
`ORIGIN TRANS` (`X'E000'`) was not probed. What a program that reads `REFINFO` does with
it is not known. `MODMAP` prints only the address.
