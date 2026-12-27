---
id: MVS-CMS-0011
title: CMS LOAD never searches a TXTLIB for a WXTRN name and an undefined weak name does not set UNRES — a later strong reference of the same name voids the weak table entry
status: tested
platform: [vm370]
sources:
  - "cc370 PR #990 (merge commit 957b63d), internals/cms-module-format.md section 7 ('Weak external') and section 15.2: the probes lib/w1, w5 to w9 and wa to wc under ld370/tests/cms/fixtures/probes/ (decks in fixtures/lib/), image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; container results, not stand results"
  - "Checked on 2026-12-22 against the committed logs, LOAD MAPs, MODMAPs and MODULE records of those probes at that commit (header, image and loader table decoded); the guest runs were not repeated"
verified_on: 2026-12-02
applies_to: [cc370, ld370]
tags: [vm370, cms, load, wxtrn, weak-external, txtlib, global, unres, loader-table, extrn]
related: [MVS-CMS-0009]
---

## The claim

- A weak external (ESD type `X'0A'`, `WXTRN`) is **never looked up in a TXTLIB**, even
  when the library holds a CSECT of that name. A weak name that stays undefined does
  **not** set `UNRES` in the MODULE header and does not raise the `LOAD` return code
  (RC 0). It is not listed under `THE FOLLOWING NAMES ARE UNDEFINED:`. `[tested]`
- If a CSECT or entry of that name is loaded some other way (an explicit deck, in either
  order), the weak reference resolves to it like an ordinary one. `[tested]`
- A weak reference left undefined is an all-zero table entry except for the value word,
  an address in the loader's work area (`0001F488` in `w1`, `0001F490` in `w8`).
  `[tested]`
- A strong reference to the same name from another deck **does** trigger the library
  search. The entry of the weak reference is then **voided** (all zero, value 0), and the
  strong reference gets an entry of its own at the position of its first mention.
  `[tested]`
- If the strong reference comes first, the table has no weak entry at all. `[tested]` That
  the second, weak mention finds the name already known is the reading of the table, not
  of the loader. `[inferred]`
- A weak reference inside a member that was pulled from a library is not searched either.
  `[tested]`

## Evidence

Decks: `WMAIN` has `DC V(Q)` and `WXTRN W` / `DC A(W)`. `WSTRONG` has `DC V(W)`. `WW` is
the CSECT `W` and `WQ` is the CSECT `Q`. `LIBW` = `TXTLIB GEN LIBW WQ WW`. `LIBV` = `VQ`
(a CSECT `Q` with `WXTRN W`) and `WW`.

```
w1  global txtlib LIBW       load WMAIN                  Ready;   UNRES 00   map: WMAIN 020000, Q 020010   (W not pulled although LIBW holds it)
    modmap:  (blank) 01F488 / Q 020010 / WMAIN 020000 / SYSREF / NUCON
w5  no GLOBAL TXTLIB         load WMAIN                  Ready(00004);  UNRES 80
    THE FOLLOWING NAMES ARE UNDEFINED:  Q                (only Q; W is not listed)
w8  global txtlib LIBV       load QMAIN                  Q from LIBV, W not pulled (map: QMAIN, Q)
w6  global txtlib LIBW       load WMAIN WW               map: WMAIN, W 020010, Q 020018   (W resolved from the explicit deck)
wa  no GLOBAL TXTLIB         load WW WMAIN               W 020000 first, then WMAIN; Q undefined (RC 4); A(W) in the image is 00020000
```

With the strong reference:

```
w7  global txtlib LIBW       load WMAIN WSTRONG          Ready;
    map:  WMAIN 020000, WSTRONG 020010, Q 020020, W 020028        (W was pulled from LIBW)
    table, file order (reverse of definition): W 020028 / WSTRONG 020010 / (blank, all zero) / Q 020020 / WMAIN 020000 / SYSREF / NUCON
    => 7 entries; the blank all-zero entry is the voided WX at its first-mention position, W of WSTRONG is a new entry after WSTRONG
wc  the same command as w7, the same result
w9  no GLOBAL TXTLIB         load WMAIN WSTRONG WW       W 020020 from the explicit deck; Q undefined (RC 4)
    modmap: W 020020 / WSTRONG 020010 / (blank, 000000) / (blank, 01F490 = Q undefined) / WMAIN 020000 / SYSREF / NUCON
wb  global txtlib LIBW       load WSTRONG WMAIN          strong reference first: map WSTRONG, WMAIN, W 020020, Q 020028;
    no entry for the WX
```

The image agrees with the table. In `w1` the words of `WMAIN` are `V(Q)` = `00020010`
and `A(W)` = `00000000` (the weak name stayed unresolved, the A-constant is zero). In
`w9` `A(W)` = `00020020` and `V(Q)` = `00000000`.

## Related

- `ld370 --cms-module` follows these rules: a `WX` left undefined does not set `UNRES`,
  and a `WX` followed by a strong `ER` keeps an all-zero, value-0 entry while the name
  gets a new entry at the `ER`'s first mention (`internals/cms-module-format.md`
  section 15.2). The value word of an undefined entry is a loader work-area address
  (`0001F4xx`). It depends on the `LOAD` options and is not a program address (section 7,
  "Undefined names in the file").
- The library phase and the `NOLIBE` and `NOAUTO` options: `MVS-CMS-0009`.

## Not verified

A weak reference in an `INCLUDE` after the first `LOAD` was not tried. Why `wb` has no
entry for the weak mention is read from the table only, not from the loader source.
