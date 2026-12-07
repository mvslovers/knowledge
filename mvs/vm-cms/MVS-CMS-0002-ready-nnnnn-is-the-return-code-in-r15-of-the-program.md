---
id: MVS-CMS-0002
title: "CMS ends a command with Ready; or Ready(nnnnn); — for a program nnnnn is whatever R15 holds when it returns"
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md sections 1, 2, 5, 7 and 10 (cc370 PR #962, commit 9d38eff): console logs of 2026-12-01, image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; probes under internals/measurements/tools/cms/ (hellorc.assemble, svc202.assemble, stkdemo.exec)"
  - "CMS User's Guide GC20-1819-2 p. 240 (a program that does not set R15 shows a meaningless number), as cited in vm-cms.md; not opened for this ingest"
  - "Read against vm-cms.md on 2026-12-07; the runs were not repeated for this ingest"
verified_on: 2026-12-01
applies_to: [cc370, mbt]
tags: [vm370, cms, ready, return-code, r15, condition-code, dmsitp141t, dmsabn]
related: [MVS-CMS-0001, MVS-CMS-0003]
---

## The claim

CMS ends every command with `Ready;` (return code 0) or `Ready(nnnnn);` (return code
`nnnnn`, five digits), followed by the times: `Ready; T=0.01/0.01 15:15:45`.
`[tested]`

For a program, `nnnnn` is **whatever register 15 holds when the program returns**. It
is the counterpart of a step's condition code. `[tested]`

- A program that does not set R15 shows a meaningless number. `[manual: CMS User's
  Guide p. 240, as cited by the spike]`
- A program interrupt is not a return code. CMS prints a message instead, for example
  `DMSITP141T OPERATION EXCEPTION OCCURRED AT ... IN ROUTINE USER PGM.`, and a system
  abend `DMSABN148T SYSTEM ABEND 001 CALLED FROM ...`. `[tested]`
- A reply of the form "`word` NOT LOGGED ON" means "that is not a CMS query": CMS
  `QUERY` hands an operand it does not know to CP, which reads it as a user id
  (`q release` gives `RELEASE NOT LOGGED ON`, `Ready(00045);`). `[tested]`

## Evidence

| Command | Result | Where the number comes from |
|---|---|---|
| `hellorc` (probe sets R15 = 12 and returns) | `ABOUT TO RETURN RC=12`, `Ready(00012);` | R15 set by the program |
| `state tmp exec a` after `erase` | `File 'TMP EXEC A' not found.`, `Ready(00028);` | CMS command, 28 = not found |
| `copyfile ... tmp exec s` | `DISK 'S1' IS READ/ONLY.`, `Ready(00036);` | 36 |
| `copyfile ... hello copy b` | `DISK 'B' NOT ACCESSED.`, `Ready(00036);` | 36 |
| second `ERASE` through `SVC 202` in the probe `svc202` | `ERASE TOOK THE ERROR RETURN`, `Ready(00028);` | the probe passes R15 = 28 on |
| `load hello3 (clear` without the TXTLIB | `THE FOLLOWING NAMES ARE UNDEFINED: GREETSUB`, `Ready(00004);` | 4 |
| `assemble cmssys` with GCCLIB's macros missing | `Ready(00012);` | 44 statements flagged |
| `stkdemo` (stacked `TYPE` lines with a bad filemode) | `Invalid mode 'ON'.`, `Ready(00024);` | 24 |
| `q release` | `RELEASE NOT LOGGED ON`, `Ready(00045);` | 45 |

`Ready(31072);` after the socket probe of `MVS-CMS-0008` is an artefact: the `LM 14,12`
at the end of that probe reloads R15 from the save area. It shows that the number is
simply what R15 holds.

## For a test driver (design only, nothing built)

Read the last line after a command: `Ready;` is RC 0, `Ready(nnnnn);` is RC `nnnnn`, a
`DMSITP14nT` or `DMSABN...` message is an error without RC. A process exit code has 8
bits, `Ready(nnnnn);` up to five digits; how a driver maps them is not decided.

## Not verified

R15 at entry to a program (no log records it). The meaning of return codes beyond those
in the table.
