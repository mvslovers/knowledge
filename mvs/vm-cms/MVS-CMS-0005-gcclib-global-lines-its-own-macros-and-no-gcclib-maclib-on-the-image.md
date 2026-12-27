---
id: MVS-CMS-0005
title: CMS-370-GCCLIB brings its own macros and names a GCCLIB MACLIB that the VM/370 CE image does not contain — the TXTLIBs are there
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md section 4, 'Run: GCCLIB's own GLOBAL line' (cc370 PR #962, commit 9d38eff): `assemble cmssys` run 2026-12-01 on image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; the GLOBAL lines are those of GCCLIB's tools/gccasm.exec and tools/gccsrch.exec as quoted there"
  - "cc370 internals/vm-cms.md section 4: `listfile * txtlib *` and the note that no GCCLIB MACLIB exists on the image"
  - "Read against vm-cms.md on 2026-12-07; the runs were not repeated for this ingest, and the GCCLIB files themselves were not opened"
verified_on: 2026-12-01
applies_to: [cc370, libc370]
tags: [vm370, cms, gcclib, global, maclib, txtlib, pdpprlg, pdpepil, cmscrab, ifo078, assemble]
related: [MVS-CMS-0004, MVS-CMS-0007, MVS-CMS-0009]
---

## The claim

GCCLIB's `tools/gccasm.exec` and `tools/gccsrch.exec` issue these two lines (which of
the two files issues which line was not recorded):

```
GLOBAL MACLIB GCCLIB CMSHRC CMSLIB OSMACRO TSOMAC
GLOBAL MACLIB GCCLIB DMSGPI CMSHRC CMSLIB OSMACRO TSOMAC
```

Both put GCCLIB's own MACLIB first. `[source: as quoted in vm-cms.md]`

- GCCLIB brings its own macros: `cmscrab`, `gcccrab`, `pdpepil`, `pdpprlg`, `vtable`,
  `vtentry`. `[source: as quoted in vm-cms.md]`
- **No `GCCLIB MACLIB` exists on the image.** The TXTLIBs do: `GCCLIB`, `GCCRES` and
  `PDPCLIB`, on A1 and again on Y2, same sizes and dates; the A1 copy is found first.
  The GLOBAL lines name a library that is not there until something creates it.
  `[tested]`

## Evidence

`cmssys.assemble` (a GCCLIB source that wraps CMS services for its C library) was
assembled with the system part of the second line and without GCCLIB's own library:

```
> global maclib dmsgpi cmshrc cmslib osmacro tsomac
> assemble cmssys
...
NUMBER OF STATEMENTS FLAGGED IN THIS ASSEMBLY =    44
Ready(00012);
```

- The only undefined operation codes (IFO078) are `PDPPRLG`, `PDPEPIL` and `CMSCRAB`:
  GCCLIB's own macros.
- The other flagged statements are undefined symbols (`CMSCRAB`, `MAINSTK`, the `@@...`
  entry labels, `ZONE2`) and one relocatability error (IFO217) on `USING CMSCRAB,R13`.
  They follow from the missing macros.
- No statement that calls a CMS system macro was flagged: the five system libraries are
  enough for the CMS part.

## The link side

With `global txtlib gcclib` the references `@@CRT0`, `@DSTAKIN`, `@DSTAKOT` and `PUTS`
of a C `hello` resolve; without it `LOAD` lists the first three as undefined and ends
with `Ready(00004);`. `[tested]` See `MVS-CMS-0007` for how that deck reached CMS.

## Not verified

What `PDPPRLG` and `PDPEPIL` generate is not recorded in the repository at that commit
and is not claimed here.
