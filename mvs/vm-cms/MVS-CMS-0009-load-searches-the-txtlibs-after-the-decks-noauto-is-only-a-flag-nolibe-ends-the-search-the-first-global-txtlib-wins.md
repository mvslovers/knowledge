---
id: MVS-CMS-0009
title: CMS LOAD searches the GLOBAL TXTLIBs after the decks — NOAUTO is only a header flag, NOLIBE ends the search, and the first TXTLIB in GLOBAL order that holds a name wins
status: tested
platform: [vm370]
sources:
  - "cc370 PR #990 (merge commit 957b63d), internals/cms-module-format.md sections 7, 15.2 and 18: the probes lib/w1 to w4, f6, ab and ba under ld370/tests/cms/fixtures/probes/ (console logs, LOAD MAP, MODMAP, MODULE records), image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; container results, not stand results"
  - "Checked on 2026-12-22 against the committed logs and MODULE records of those probes at that commit (header, image and loader table decoded); the guest runs were not repeated"
verified_on: 2026-12-02
applies_to: [cc370, ld370]
tags: [vm370, cms, load, txtlib, global, noauto, libe, nolibe, library-phase, flag2, unres, genmod]
related: [MVS-CMS-0005, MVS-CMS-0007, MVS-CMS-0011]
---

## The claim

After `LOAD` has read the decks named on the command line, it searches the TXTLIBs
named by `GLOBAL TXTLIB` for the names that are still undefined. `[tested]`

- `LOAD ... (NOAUTO` does **not** stop that search. With `GLOBAL TXTLIB LIBW` set, the
  member is pulled in exactly as without the option. The only difference in the MODULE
  is bit `X'10'` of the header flag byte `FLAG2` (header +33): `X'90'` instead of
  `X'80'`. `[tested]`
- `LIBE` changes nothing in the MODULE (`FLAG2 X'80'`, the same table). `[tested]`
- `NOLIBE` **ends the search**. A name that only a TXTLIB can supply stays undefined.
  `LOAD` writes `THE FOLLOWING NAMES ARE UNDEFINED:` and ends with `Ready(00004);`. The
  MODULE has `UNRES X'80'` (header +42) and `FLAG2 X'81'`. `GENMOD` still writes it.
  `[tested]`
- With `GLOBAL TXTLIB LIBA LIBB`, a name that both libraries hold is taken from the
  **first library in `GLOBAL` order**. A name that only one library holds is found in
  whichever one has it. `[tested, one name measured in both orders]`
- The table entry (loader table, last record of the MODULE) of a name that the library
  phase looked up has `REFLG2 X'04'` on top of `X'02'` for a CSECT, so `X'06'`. A deck
  named on the command line has `X'02'` only. `[tested]`

## Evidence

Deck `WMAIN` has `DC V(Q)`. The library `LIBW` (made with `TXTLIB GEN LIBW WQ WW`)
holds `Q` (member `WQ`) and `W` (member `WW`).

```
w1  global txtlib LIBW  /  load WMAIN (clear map          Ready;          FLAG2 80  UNRES 00
    load map:  WMAIN SD 020000 / Q SD 020010
w2  global txtlib LIBW  /  load WMAIN (clear map noauto   Ready;          FLAG2 90  UNRES 00
    load map:  WMAIN SD 020000 / Q SD 020010            (same as w1)
w3  global txtlib LIBW  /  load WMAIN (clear map libe     Ready;          FLAG2 80  UNRES 00   (same as w1)
w4  global txtlib LIBW  /  load WMAIN (clear map nolibe   Ready(00004);   FLAG2 81  UNRES 80
    THE FOLLOWING NAMES ARE UNDEFINED:
    Q
```

`f6` repeats the `NOLIBE` case with the other options of the command added
(`load QMAIN (clear map noauto nolibe type norep noinv nomap`, `QMAIN` has `V(Q)`):
`Q` stays undefined, `Ready(00004);`, `FLAG2 X'DF'`, `UNRES X'80'`. `[tested]`

Several TXTLIBs, probes `ab` and `ba`. Deck `LMAIN` has `V(P)`, `V(Q)`, `V(X)`. The
member `P` has `V(R)` and member `Q` has `V(S)`.

```
txtlib gen LIBA MQ MR XA        (Q, R, and a CSECT X whose data is 'xa')
txtlib gen LIBB MP MS XB        (P, S, and a CSECT X whose data is 'xb')
ab  global txtlib LIBA LIBB  /  load LMAIN (clear map
ba  global txtlib LIBB LIBA  /  load LMAIN (clear map
```

Both runs give the same load map (`LMAIN 020000`, `P 020018`, `Q 020028`, `X 020038`,
`R 020040`, `S 020048`), so the map does not show which library supplied `X`. The image
does: the 8 bytes at `X'20038'` are `A7 81 ...` (`xa`) in `ab` and `A7 82 ...` (`xb`)
in `ba`. The table entries of the pulled members in both runs all have `REFLG2 X'06'`.
The entry of `LMAIN` has `X'02'`. `[tested]`

## Related

- `ld370 --cms-module` takes `-l` libraries in command-line order the same way, and
  models `NOAUTO` and `LIBE` as flag-only and `NOLIBE` as "stop the search"
  (`internals/cms-module-format.md` section 15.2). The layout of a TXTLIB file is
  section 18 there.
- The library phase with the GCCLIB TXTLIB is in `MVS-CMS-0005` and `MVS-CMS-0007`.
- A weak external is not searched for in the library phase: `MVS-CMS-0011`.

## Not verified

The AUTO search of the disks' TXTLIBs without a `GLOBAL TXTLIB` list (`LIBRARY` cards,
`AUTO` off in a disk search) was not measured. What `NOAUTO` is for, if it does not
stop the search with `GLOBAL TXTLIB` set, is not known from these runs. Only its effect
on the MODULE is. Which library wins was measured for one name (`X`) in both orders.
