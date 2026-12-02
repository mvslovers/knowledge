# CMS `ASSEMBLE` TEXT deck and as370 deck of the same statements: byte-identical except 12 bytes of the END card

Source: CMS spike MVS-2249, part MVS-2250/MVS-2258 (Paperclip). cc370 PR #962 (draft, `spike/vm-cms`, head `9d38eff`),
`internals/vm-cms.md` section 3; QA re-measured it on MVS-2258 (own `as370` run on `hellox.assemble`: 560 bytes,
identical to the attachment; `cmp -l | wc -l` = 12). Platform: own throwaway container, image
`rosspatterson/vm370:1.6.12` (CMS CE V1 R1.2), 2026-12-01; host side: cc370 `as370`/`file370`.

## Finding

The CMS `TEXT` file written by `assemble` is an OS/360 object deck (80-byte cards: ESD, TXT, RLD, END). The deck `as370`
writes from the same statements is byte-identical in cards 1 to 6; only the END card differs, in the translator
identification (columns 33 to 47, 12 bytes).

| | cols 33-42 | cols 44-47 | cols 48-52 (date) |
|---|---|---|---|
| CMS assembler (IFOX family, listing stamp `ASM 0201`) | `15741SC103` | `0201` | `26335` |
| `as370` | `ASM370` | `0100` | `26335` |

The date is the day of assembly (year 26, day 335) in both; they agree only because both were made the same day.

## Evidence

`hello.assemble` (17 lines: `SAVE`, `WRTERM`, `RETURN`) assembled on CMS: `HELLO TEXT A1`, `F 80`, 7 records, 560 bytes.
`as370` has no CMS macro library, so `hellox.assemble` has the same statements with the three macro calls replaced by
the instructions the CMS listing shows. The TEXT file was fetched to the host with the emulated punch writing raw bytes.

```
$ as370 -o hellox.obj hellox.assemble
$ file370 hello.text hellox.obj
hello.text: OS/360 object deck -- 1 section(s) (first HELLO), 169B text, 1 RLD card(s)
hellox.obj: OS/360 object deck -- 1 section(s) (first HELLO), 169B text, 1 RLD card(s)
$ cmp -l hellox.obj hello.text | wc -l
12
```

Both files: 7 cards in the order ESD, TXT x4, RLD, END. The comparison is of the assembler output for hand-expanded
macros, not of two assemblers on the same macro source.

## The reverse direction (loading an as370 deck on CMS)

The `hellox` deck itself was not loaded. Two other as370 decks were: the deck from `cc370 -mcms` plus `as370` for a C
`hello` (8 cards, 640 bytes) and a 30-card deck that opens a CMS file, writes three lines and reads them back. `LOAD`
accepted both and the MODULEs ran (`Hello, world`; `fileio ok: 3 lines written and read back`). Cards came in through
the EBCDIC reader (see the note on binary decks through the reader). Also in MVS-2252: `SYM` cards are invalid in this
release and are ignored.
