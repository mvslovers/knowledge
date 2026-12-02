# CMS-370-GCCLIB: its GLOBAL MACLIB lines, its own macros, and no GCCLIB MACLIB on the VM/370 CE image

Source: CMS spike. cc370 PR #962 (`spike/vm-cms`, commit `9d38eff`), `internals/vm-cms.md` section 4 ("Run: GCCLIB's
own GLOBAL line"). Platform: own throwaway container, image `rosspatterson/vm370:1.6.12`, 2026-12-01. Container
result, not a stand result.

## Finding

- GCCLIB's `tools/gccasm.exec` and `tools/gccsrch.exec` issue these two lines:

  ```
  GLOBAL MACLIB GCCLIB CMSHRC CMSLIB OSMACRO TSOMAC
  GLOBAL MACLIB GCCLIB DMSGPI CMSHRC CMSLIB OSMACRO TSOMAC
  ```

  Both put GCCLIB's own MACLIB first, then the system libraries (which of the two files issues which line was not
  recorded in the spike).
- GCCLIB brings its own macros: `cmscrab`, `gcccrab`, `pdpepil`, `pdpprlg`, `vtable`, `vtentry`.
- **No `GCCLIB MACLIB` exists on the image.** The TXTLIBs do (`GCCLIB`, `GCCRES`, `PDPCLIB` TXTLIB, on A1 and again
  on Y2, same sizes and dates; the A1 copy is found first). The GLOBAL lines above therefore name a library that is not
  there until something creates it.

## Evidence

`cmssys.assemble` (a GCCLIB source that wraps CMS services for its C library) was assembled with the system part of
the second line and without GCCLIB's own library: `global maclib dmsgpi cmshrc cmslib osmacro tsomac`, then
`assemble cmssys`. Result: `NUMBER OF STATEMENTS FLAGGED IN THIS ASSEMBLY = 44`, `Ready(00012);`.

- The only undefined operation codes (IFO078) are `PDPPRLG`, `PDPEPIL` and `CMSCRAB`: GCCLIB's own macros.
- The other flagged statements are undefined symbols (`CMSCRAB`, `MAINSTK`, the `@@...` entry labels, `ZONE2`) and one
  relocatability error (IFO217) on `USING CMSCRAB,R13`. They follow from the missing macros.
- No statement that calls a CMS system macro was flagged: the five system libraries are enough for the CMS part.

## Not verified

What `PDPPRLG` and `PDPEPIL` generate is not recorded in the repository at this commit and is not claimed here.

Linking against GCCLIB (the `LOAD` side) is a separate finding: with `global txtlib gcclib` the references `@@CRT0`,
`@DSTAKIN`, `@DSTAKOT` and `PUTS` resolve; without it `LOAD` lists them as undefined and ends with `Ready(00004);`.
