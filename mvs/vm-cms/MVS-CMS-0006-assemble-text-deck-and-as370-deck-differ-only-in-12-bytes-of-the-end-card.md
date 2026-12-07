---
id: MVS-CMS-0006
title: The CMS ASSEMBLE TEXT deck and the as370 deck of the same statements are byte-identical except 12 bytes of the END card (the translator identification)
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md section 3 (cc370 PR #962, commit 9d38eff): hello.assemble assembled on CMS 2026-12-01 (image rosspatterson/vm370:1.6.12, CMS V1 R1.2, own throwaway container), hellox.assemble assembled with as370, compared with file370 and cmp; sources under internals/measurements/tools/cms/"
  - "cc370 internals/cms-module-format.md, loader card table: SYM cards are invalid in this release (cc370 PR #963, commit df7b828)"
  - "Read against both documents on 2026-12-07; the comparison was not repeated for this ingest"
verified_on: 2026-12-01
applies_to: [cc370]
tags: [vm370, cms, assemble, text, object-deck, as370, end-card, ifox, file370, esd, txt, rld]
related: [MVS-CMS-0007]
---

## The claim

The CMS `TEXT` file written by `assemble` is an OS/360 object deck: 80-byte cards, in
the order ESD, TXT (four), RLD, END. The deck `as370` writes from the same statements is
**byte-identical in cards 1 to 6**; only the END card differs, in the translator
identification (columns 33 to 47, 12 bytes). `[tested]`

| | cols 33-42 | cols 44-47 | cols 48-52 (date) |
|---|---|---|---|
| CMS assembler (IFOX family, listing stamp `ASM 0201`) | `15741SC103` | `0201` | `26335` |
| `as370` | `ASM370` | `0100` | `26335` |

The date is the day of assembly (year 26, day 335) in both; they agree only because both
were made on the same day.

## Evidence

`hello.assemble` (17 lines: `SAVE`, `WRTERM`, `RETURN`) assembled on CMS gives
`HELLO TEXT A1`, `F 80`, 7 records, 560 bytes. `as370` has no CMS macro library, so
`hellox.assemble` has the same statements with the three macro calls replaced by the
instructions the CMS listing shows. The TEXT file was fetched to the host with the
emulated punch writing raw bytes.

```
$ as370 -o hellox.obj hellox.assemble
$ file370 hello.text hellox.obj
hello.text: OS/360 object deck -- 1 section(s) (first HELLO), 169B text, 1 RLD card(s)
hellox.obj: OS/360 object deck -- 1 section(s) (first HELLO), 169B text, 1 RLD card(s)
$ cmp -l hellox.obj hello.text | wc -l
12
```

The comparison is of the assembler output for hand-expanded macros, not of two
assemblers on the same macro source.

## The reverse direction

The `hellox` deck itself was not loaded on CMS. Two other as370 decks were: the deck
from `cc370 -mcms` plus `as370` for a C `hello` (8 cards, 640 bytes) and a 30-card deck
that opens a CMS file, writes three lines and reads them back. `LOAD` accepted both and
the MODULEs ran (`Hello, world`; `fileio ok: 3 lines written and read back`). `[tested]`
The cards came in through the EBCDIC reader (`MVS-CMS-0007`).

A `SYM` card is an invalid card on this release: reported in the load map, ignored
(`MVS-CMS-0001`). Do not emit one. `[source: DMSLDR, as read in cms-module-format.md]`
