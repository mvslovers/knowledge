---
id: MVS-CMS-0003
title: A CMS MODULE is an absolute storage image — it runs where it was loaded (X'20000' by default), so a program that calls another MODULE through SVC 202 must be loaded with ORIGIN 30000
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md sections 5 and 7 (cc370 PR #962, commit 9d38eff): console logs of 2026-12-01, image rosspatterson/vm370:1.6.12 (CMS V1 R1.2), own throwaway container; probes svc202.assemble and plshow.assemble under internals/measurements/tools/cms/"
  - "cc370 internals/cms-module-format.md sections 8 and 9 (cc370 PR #963, commit df7b828): entry rule, no relocation data, GENMOD option table (DMSMOD source sequence 00676000-00695000, as cited there)"
  - "CMS User's Guide GC20-1819-2 p. 242-243 (load the caller higher), as cited in vm-cms.md; not opened for this ingest"
  - "Read against both documents on 2026-12-07; the runs were not repeated for this ingest"
verified_on: 2026-12-01
applies_to: [cc370, mbt]
tags: [vm370, cms, module, genmod, load, origin, svc202, plist, eplist, rldsave, relocation]
related: [MVS-CMS-0001, MVS-CMS-0002, MVS-CMS-0010]
---

## The claim

`LOAD` puts the program at the start of the user program area, **X'20000'**.
`GENMOD` writes the storage image as `fn MODULE`. Typing the name then loads and runs
it. A MODULE is **not relocatable**: it is generated at the address it was loaded at
and starts there. Without `ORIGIN` that address is X'20000'. `[tested]`

```
> load hello (clear
> type load map a
HELLO    SD 020000
> genmod hello
> listfile hello module a ( label
HELLO    MODULE   A1  V   176      3      1  12/01/26   15:16  MNT191
> hello
HELLO, WORLD FROM CMS
```

`LOAD MAP A5` is rewritten by every `LOAD`. The MODULE of the 169-byte `hello` is `V`
format, LRECL 176, 3 records. `[tested]`

## A caller of another MODULE

A MODULE that is called as a command from a program is loaded at X'20000' as well. The
calling program must therefore sit elsewhere:

```
> load svc202 (clear origin 30000
> genmod svc202
> svc202
R0=0003016C R1=0003011C
...
FENCE X'FF' REACHED
ERASE RETURNED NORMALLY
ERASE TOOK THE ERROR RETURN
Ready(00028);
```

The probe builds an EPLIST and a PLIST and calls `PLSHOW` (a MODULE, so at X'20000'),
then `ERASE` twice, all through `SVC 202`. The addresses in R0 and R1 lie above
X'30000'. `[tested]`

The first attempt without `ORIGIN` did not come back to `Ready;`: the probe run timed
out, the console stopped answering, and the virtual machine had to be logged on again.
`[tested]` What happened to the storage was not analysed. The reading "the caller is
overwritten by the called module" is the manual's and the spike's, not a recorded dump.
`[manual: User's Guide p. 243; inferred]`

A system MODULE is found like any other command: `listfile * module *` shows
`ASSEMBLE MODULE S2`, `COPYFILE MODULE S2`, `FILEDEF MODULE S2`, `LISTFILE MODULE S2`
and many more. `[tested]`

## What the cc370 format document adds

- **No relocation data.** GENMOD rejects `RLDSAVE` on this release (`INVALID OPTION
  RLDSAVE`, RC 24). A MODULE loaded at another address is another MODULE.
  `[source: DMSMOD option table, as read in cms-module-format.md section 9; tested]`
- **Entry rule of a host-side writer** (`--entry`, else the first END-card address,
  else the first TXT address of the load). For `hello` the END address X'20018' wins
  over the first TXT address. `[source and tested, cms-module-format.md section 8]`
- The record layout of the MODULE is in `internals/cms-module-format.md`, not here.

## Not verified

`main` returning a value other than 0 on CMS, programs with arguments, and the
registers at entry to a program (R12 and R15 at entry were not recorded; the manual
gives R1 = PLIST, R13 = save area, R14 = return address, R12 = entry point).
