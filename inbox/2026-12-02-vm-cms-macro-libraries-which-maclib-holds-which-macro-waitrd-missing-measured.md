# VM/370 CE CMS: which MACLIB holds which macro; WAITRD is in none of the 14

Source: CMS spike MVS-2249, part MVS-2250/MVS-2258 (Paperclip). cc370 PR #962 (draft, branch `spike/vm-cms`,
head `9d38eff`), `internals/vm-cms.md` section 4 and "Open questions" 3; document `macro-provenance` on MVS-2258.
Platform: own throwaway container from the public image `rosspatterson/vm370:1.6.12` (CMS Community Edition V1 R1.2,
user MAINTC), 2026-12-01. Container result, not a stand result. Raw data: attachment `cms-spike-logs-2258.tgz` on
MVS-2258 (`maps/*.txt`, one `maclib map` per library), sha256 `c153ab02...`. The maps were counted again by QA (MVS-2258).

## Finding

The image has 14 MACLIBs (`listfile * maclib *`). Which macro lives in which library was read from `maclib map`,
not from the text of the libraries:

| Macro | CMSLIB | DMSGPI | CMSHRC | OSMACRO | TSOMAC |
|---|---|---|---|---|---|
| DMSFREE, DMSFRET | yes | yes | - | - | - |
| FSOPEN, FSREAD, FSWRITE, FSCLOSE, FSSTATE, FSERASE | yes | yes | - | - | - |
| WRTERM, LINEDIT, REGEQU, PRINTL, PUNCHC | yes | yes | - | - | - |
| RDTERM, NUCON | yes | yes | yes | - | - |
| EPLIST, USERSAVE | - | yes | yes | - | - |
| SAVE, RETURN, OPEN, CLOSE, GET, PUT, DCB, GETMAIN, FREEMAIN | - | - | - | yes | - |
| WAITRD | in none of the 14 MACLIBs (WAITT and WAITD exist) | | | | |

- Member counts: CMSLIB 102, DMSGPI 104, OSMACRO 111, CMSHRC 18, TSOMAC 75.
- DMSGPI has exactly the members of CMSLIB plus EPLIST and USERSAVE. CMSHRC is a different, smaller set that also
  holds EPLIST and USERSAVE.
- The CMS system macros are in CMSLIB/DMSGPI. The OS-style macros a C or assembler program uses (SAVE, RETURN, OPEN,
  GET, PUT, DCB, GETMAIN) are in OSMACRO, not in CMSLIB. A program that uses both needs both on the `GLOBAL MACLIB`
  line.
- `WAITRD` is in none of the 14 MACLIBs, although `WAITT` and `WAITD` are. Whether it belongs to another CMS release
  or has a different name is open (spike "Open questions" 3).

## Which macros were actually run

Assembled and run in own probes: DMSFREE/DMSFRET, WRTERM, SAVE/RETURN, OPEN/CLOSE/GET/PUT/DCB (probe `fdemo`) and
the SVC 202 path. **Known only from the maps, never assembled:** FSOPEN, FSREAD, FSWRITE, FSCLOSE, FSSTATE, FSERASE,
RDTERM, NUCON, LINEDIT, PRINTL, PUNCHC, REGEQU, GETMAIN, FREEMAIN. Do not read the table as "this macro works".

## What the `WRTERM MSG,MSGLEN` call leaves in the object code

From the assembler listing, not from the macro text: `BAL 1` over an inline parameter list (the name `TYPLIN` in 8
bytes, flag `01` with the 3-byte address of the message, then `C2` (EBCDIC `B`), `00` and the 2-byte length) and an `SVC 202`, followed
by a 4-byte error-return address. Two address constants, hence two relocation entries (`08` and `0C`).

## Not in this note

Licence and provenance of the IBM macro libraries: the spike makes no assessment and the board decides (MVS-2249).
No macro text is quoted here or in the repository.
