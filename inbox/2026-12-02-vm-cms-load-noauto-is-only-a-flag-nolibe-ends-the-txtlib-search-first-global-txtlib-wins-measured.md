# CMS LOAD library phase: `NOAUTO` is only a header flag, `NOLIBE` ends the TXTLIB search, and with several TXTLIBs the first one in `GLOBAL` order that has a name wins

Source: CMS MODULE writer for `ld370`. cc370 PR #990 (merge commit `957b63d`), `internals/cms-module-format.md` sections 7, 15.2 and 18; the guest logs are the probes `lib/w1`..`w4`, `f6`, `ab`, `ba` under `ld370/tests/cms/fixtures/probes/`. Platform: own throwaway container, image `rosspatterson/vm370:1.6.12` (CMS CE V1 R1.2), 2026-12. Container results, not stand results.

## Finding

After `LOAD` has read the decks named on the command line, it searches the TXTLIBs named by `GLOBAL TXTLIB` for the names that are still undefined.

- `LOAD ... (NOAUTO` does **not** stop that search. With `GLOBAL TXTLIB LIBW` set, the member is pulled in exactly as without the option. The only difference in the MODULE is bit `X'10'` in the header flag byte `FLAG2` (header +33): `X'90'` instead of `X'80'`.
- `LIBE` changes nothing in the MODULE (`FLAG2 X'80'`, the same table).
- `NOLIBE` **ends the search**: a name that only a TXTLIB could supply stays undefined. `LOAD` writes `THE FOLLOWING NAMES ARE UNDEFINED:` and ends with `Ready(00004);`; the MODULE has `UNRES X'80'` (header +42) and `FLAG2 X'81'`. `GENMOD` still writes it.
- With `GLOBAL TXTLIB LIBA LIBB` a name that both libraries hold is taken from the **first library in `GLOBAL` order**. Names that only one library holds are found in whichever one has them.
- A table entry (loader table, last record of the MODULE) of a name that the library phase looked up gets `REFLG2 X'04'` on top of `X'02'` for a CSECT (`X'06'`). An explicit deck on the command line gets `X'02'` only.

## Evidence

Deck `WMAIN` has `DC V(Q)`; library `LIBW` (made with `TXTLIB GEN LIBW WQ WW`) holds `Q` (member `WQ`) and `W` (member `WW`).

```
w1  global txtlib LIBW  /  load WMAIN (clear map          Ready;            FLAG2 80  UNRES 00
    load map:  WMAIN SD 020000 / Q SD 020010
w2  global txtlib LIBW  /  load WMAIN (clear map noauto   Ready;            FLAG2 90  UNRES 00
    load map:  WMAIN SD 020000 / Q SD 020010            (same as w1)
w3  global txtlib LIBW  /  load WMAIN (clear map libe     Ready;            FLAG2 80  UNRES 00   (same as w1)
w4  global txtlib LIBW  /  load WMAIN (clear map nolibe   Ready(00004);     FLAG2 81  UNRES 80
    THE FOLLOWING NAMES ARE UNDEFINED:
    Q
```

`f6` repeats the `NOLIBE` case with the other options of the command added (`noauto nolibe type norep noinv nomap`): `Q` stays undefined, `Ready(00004);`, `FLAG2 X'DF'`.

Several TXTLIBs, probes `ab` and `ba`. Deck `LMAIN` has `V(P)`, `V(Q)`, `V(X)`; `P`, `Q` refer to `R` and `S`.

```
txtlib gen LIBA MQ MR XA        (Q, R, and a CSECT X whose data is 'xa')
txtlib gen LIBB MP MS XB        (P, S, and a CSECT X whose data is 'xb')
ab  global txtlib LIBA LIBB  /  load LMAIN (clear map
ba  global txtlib LIBB LIBA  /  load LMAIN (clear map
```

Both runs give the same load map (`LMAIN 020000`, `P 020018`, `Q 020028`, `X 020038`, `R 020040`, `S 020048`), so the map does not show which library supplied `X`. The image does: the 8 bytes at `X'20038'` are `A7 81 ...` (`xa`) in `ab` and `A7 82 ...` (`xb`) in `ba`.

The table entries of the pulled members in `ab` and `ba` all end with `REFLG2 06`; the entry of `LMAIN` is `02`.

## Related (`internals/cms-module-format.md`)

- Section 15.2, "Libraries": `ld370 --cms-module` takes `-l` libraries in command-line order the same way, restarts the search at the first unresolved name in table order after every pulled member (measured with the 21-member `hello` link, not with other shapes), and models `NOAUTO`/`LIBE` as flag-only and `NOLIBE` as "stop the search".
- Section 18: the layout of a TXTLIB file.

## Not verified

The AUTO search of the disks' TXTLIBs without a `GLOBAL TXTLIB` list (`LIBRARY` cards, `AUTO` off in a disk search) was not measured. What `NOAUTO` is for, if it does not stop the search with `GLOBAL TXTLIB` set, is not known from these runs; only its effect on the MODULE is.
