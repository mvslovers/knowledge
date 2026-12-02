# CMS: `Ready(nnnnn);` shows the return code, which for a program is R15 at its return; `Ready;` means 0

Source: CMS spike MVS-2249, part MVS-2250/MVS-2258 (Paperclip). cc370 PR #962 (draft, `spike/vm-cms`, head `9d38eff`),
`internals/vm-cms.md` sections 2, 5, 7 and 10. Platform: own throwaway container, image `rosspatterson/vm370:1.6.12`
(CMS CE V1 R1.2), 2026-12-01. Container result, not a stand result. QA checked the excerpts against the raw logs.

## Finding

- CMS ends every command with `Ready;` (return code 0) or `Ready(nnnnn);` (return code nnnnn, five digits). The `T=`
  times follow after the semicolon: `Ready; T=0.01/0.01 15:15:45`.
- For a program the return code is **whatever it leaves in register 15** when it returns. This is the CMS counterpart
  of a step's condition code.
- A program that does not set R15 shows a meaningless number. The manual says so (CMS User's Guide p. 240).
- A program interrupt is not a return code: CMS prints a message (`DMSITP141T OPERATION EXCEPTION OCCURRED AT ... IN
  ROUTINE USER PGM.`) instead.

## Evidence (all from the console logs)

| Command | Result | Source of the number |
|---|---|---|
| `hellorc` (probe sets R15 = 12 and returns) | `ABOUT TO RETURN RC=12`, `Ready(00012);` | R15 set by the program |
| `state tmp exec a` after `erase` | `File 'TMP EXEC A' not found.`, `Ready(00028);` | CMS command, RC 28 = not found |
| `copyfile ... tmp exec s` | `DISK 'S1' IS READ/ONLY.`, `Ready(00036);` | RC 36 |
| `copyfile ... hello copy b` | `DISK 'B' NOT ACCESSED.`, `Ready(00036);` | RC 36 |
| second `ERASE` through `SVC 202` in the probe `svc202` | `ERASE TOOK THE ERROR RETURN`, `Ready(00028);` | the probe passes R15 = 28 on |
| `load hello3 (clear` without the TXTLIB | `THE FOLLOWING NAMES ARE UNDEFINED: GREETSUB`, `Ready(00004);` | RC 4 |
| `load hello3 (clear noauto`, same | `Ready(00004);` | RC 4 |
| `assemble cmssys` with GCCLIB macros missing | `Ready(00012);` | 44 statements flagged |
| `stkdemo` (stacked `TYPE` lines with a bad filemode) | `Invalid mode 'ON'.`, `Ready(00024);` | RC 24 |
| `q release` (not a CMS query; passed to CP as a userid) | `RELEASE NOT LOGGED ON`, `Ready(00045);` | RC 45 |

- A reply of the form "`word` NOT LOGGED ON" means "that is not a CMS query": CMS `QUERY` passes an operand it does not
  know on to CP.
- `Ready(31072);` after the socket probe is an artefact: the `LM 14,12` at the end of the probe reloads R15 from the
  save area. It shows that the number is simply what R15 holds.

## Use by a test driver (design only, nothing built)

Read the last line after a command: `Ready;` is RC 0, `Ready(nnnnn);` is RC nnnnn, a `DMSITP14nT`/`DMSABN...` message
is an error without RC. Process exit codes are 8 bits, `Ready(nnnnn);` has up to five digits; a driver has to decide
how to map them (MVS-2253, plugin sketch).

## Not verified

R15 at entry to a program (no log records it). The meaning of codes beyond those in the table.
