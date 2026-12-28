---
id: MVS-CMS-0001
title: The CMS in the VM/370 CE image is Community Edition V1 R1.2 — the image tag 1.6.12 names the image, not CMS
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md section 0 (cc370 PR #962, commit 9d38eff): own throwaway container made from the public image rosspatterson/vm370, tag 1.6.12, runs of 2026-12-01; `q cmslevel` and the logon banner quoted there"
  - "cc370 internals/cms-module-format.md, header and sections 9 and 17 (cc370 PR #963, commit df7b828): target product, RLDSAVE and SYM card divergences of this release"
  - "Read against both documents on 2026-12-07; the runs were not repeated for this ingest"
verified_on: 2026-12-01
applies_to: [cc370, libc370, mbt]
tags: [vm370, cms, cmslevel, community-edition, spinhawk, image-version, rosspatterson]
related: [MVS-CMS-0002, MVS-CMS-0003, MVS-CMS-0008, MVS-CMS-0013, MVS-CMS-0016]
---

## The claim

The CMS of the public image `rosspatterson/vm370:1.6.12` is **CMS V1 R1.2**,
Community Edition, on VM/370 Release 6. `[tested]`

```
q cmslevel
VM/370 CMS Community Edition Version 1 Release 1.2
```

The logon/IPL banner reads `VM Community Edition V1 R1.2`.

**1.6.12 is the tag of the image.** It is not a CMS level; a statement "CMS 1.6.12"
or "CMS 1.1.2" is wrong for this image. `[inferred: the tag and the measured
level differ]`

Every result in `cc370 internals/vm-cms.md` and `internals/cms-module-format.md`
holds for this one level. The socket measurements ran on the emulator in the
image, Spinhawk (it reports Hercules version 3.13+H0782), and on SDL Hyperion only
where stated (`MVS-CMS-0008`).

## Release-bound behaviour recorded in the cc370 documents

- GENMOD has no `RLDSAVE` option: `INVALID OPTION RLDSAVE`, RC 24 (`MVS-CMS-0003`).
  `[source: DMSMOD option table, as read in cms-module-format.md section 9; tested]`
- A `SYM` card in a TEXT deck is an invalid card: it is reported in the load map and
  ignored, the load continues with RC 0. `[source: DMSLDR, as read in
  cms-module-format.md; tested]`

## Setup facts of the image, as found

- `ipl cms` works. `ipl 190` fails with `DMSINI260T` at 15360K of virtual storage
  and leaves a disabled wait. `[tested]`
- User `MAINTC` has the A-disk 191, read/write, a 50-cylinder 3350 minidisk. `[tested]`
- Not recorded: how CP itself is started, and what the other users of the image
  (`OPERATOR`, `WAKEUP`, `CMSBATCH`, `CPWATCH`) do beyond being disconnected.

## Manuals used for page references in the cc370 documents

The April 1981 (PLC 17) editions of the *CMS Command and Macro Reference*
(GC20-1818-3), the *CMS User's Guide* (GC20-1819-2) and the *CP Command Reference for
General Users* (GC20-1820-4). *CMS Program Logic* (SY20-0887) was not available to
that work.

## Not in this document

Licence and provenance of the IBM macro libraries in the image: no assessment is made
here; see maclib370#10.
