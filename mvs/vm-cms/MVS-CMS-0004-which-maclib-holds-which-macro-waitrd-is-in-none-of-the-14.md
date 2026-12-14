---
id: MVS-CMS-0004
title: VM/370 CE CMS — which MACLIB holds which macro; OS-style macros are in OSMACRO, not CMSLIB, and WAITRD is in none of the 14 MACLIBs
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md section 4 (cc370 PR #962, commit 9d38eff): `listfile * maclib *` and `maclib map` of CMSLIB, OSMACRO and DMSGPI, run 2026-12-01 on image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; probes under internals/measurements/tools/cms/"
  - "cc370 internals/vm-cms.md section 3: the WRTERM listing, from the assembler listing of hello.assemble"
  - "Read against vm-cms.md on 2026-12-07; the runs were not repeated for this ingest. The complete per-library map files are not in the repository"
verified_on: 2026-12-01
applies_to: [cc370, mbt]
tags: [vm370, cms, maclib, cmslib, dmsgpi, cmshrc, osmacro, tsomac, wrterm, waitrd, global]
related: [MVS-CMS-0005]
---

## The claim

The image has 14 MACLIBs (`listfile * maclib *`): CMSHRC, CMSLIB, DMKHRC, DMKMAC,
DMMMAC, DMSGPI, DMSLCL, DOSMACRO, OSMACRO, OSMACRO1 and TSOMAC on the system disk
(S2), OS360, XMACRO and XMSOURCE on the extension disk (Y2). `[tested]`

Which macro lives in which library was read from `maclib map`, **not from the text of
the libraries**. The map excerpts of CMSLIB, OSMACRO and DMSGPI are in `vm-cms.md`; a
blank cell means the spike's table lists nothing there. The per-library map of CMSHRC
and the member list of TSOMAC are not in the repository. `[tested]`

| Macro | CMSLIB | DMSGPI | CMSHRC | OSMACRO |
|---|---|---|---|---|
| DMSFREE, DMSFRET | yes | yes | | |
| FSOPEN, FSREAD, FSWRITE, FSCLOSE, FSSTATE, FSERASE | yes | yes | | |
| WRTERM, LINEDIT, REGEQU, PRINTL, PUNCHC | yes | yes | | |
| RDTERM, NUCON | yes | yes | yes | |
| EPLIST, USERSAVE | | yes | yes | |
| SAVE, RETURN, OPEN, CLOSE, GET, PUT, DCB, GETMAIN, FREEMAIN | | | | yes |
| WAITRD | in none of the 14 MACLIBs (WAITT and WAITD exist) | | | |

- Member counts: CMSLIB 102, DMSGPI 104, OSMACRO 111, CMSHRC 18, TSOMAC 75.
- DMSGPI has exactly the members of CMSLIB plus EPLIST and USERSAVE. CMSHRC is a
  different, smaller set that also holds EPLIST and USERSAVE.
- The OS-style macros an assembler or C program uses (SAVE, RETURN, OPEN, GET, PUT,
  DCB, GETMAIN) are in OSMACRO, not in CMSLIB. A program that uses both kinds needs
  both on the `GLOBAL MACLIB` line.
- `WAITRD` is in none of the 14 MACLIBs, although `WAITT` and `WAITD` are. Whether it
  belongs to another CMS release or has a different name is open.

`GLOBAL` is a per-session list, searched left to right; `GLOBAL` with no operand
clears it. Without a macro library a macro call such as `WRTERM` is an undefined
operation code. `[tested]`

## Which macros were actually run

Assembled and run in own probes: DMSFREE/DMSFRET, WRTERM, SAVE/RETURN,
OPEN/CLOSE/GET/PUT/DCB (probe `fdemo`) and the SVC 202 path. **Known only from the
maps, never assembled:** FSOPEN, FSREAD, FSWRITE, FSCLOSE, FSSTATE, FSERASE, RDTERM,
NUCON, LINEDIT, PRINTL, PUNCHC, REGEQU, GETMAIN, FREEMAIN. Do not read the table as
"this macro works".

## What `WRTERM MSG,MSGLEN` leaves in the object code

From the assembler listing of `hello.assemble`, not from the macro text: `BAL 1` over an
inline parameter list, then `SVC 202`, then a 4-byte error-return address. `[tested]`

| Offset | Bytes | Meaning |
|---|---|---|
| X'20' | `4510 C034` | `BAL 1` over the list, so R1 points to it |
| X'24' | `E3E8D7D3C9D54040` | the name `TYPLIN`, 8 bytes |
| X'2C' | `01 000094` | flag `01` and the 3-byte address of `MSG` |
| X'30' | `C2 00 0015` | flag `C2` (EBCDIC `B`), `00`, and the 2-byte length of `MSG` |
| X'34' | `0ACA` | `SVC 202` |
| X'36' | `0000003A` | 4-byte address to continue at on error (here the next instruction) |

The 3-byte and the 4-byte address constant are the two relocation entries of the
listing (flags `08` at X'2D', `0C` at X'36').

No macro text is quoted here. Licence and provenance of the IBM macro libraries: no
assessment is made; see maclib370#10.
