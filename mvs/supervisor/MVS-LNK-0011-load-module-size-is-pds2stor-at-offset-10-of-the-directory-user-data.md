---
id: MVS-LNK-0011
title: The storage size of a load module is PDS2STOR, three bytes at offset 10 of its PDS directory user data
status: tested
platform: [mvs38j]
sources:
  - "UFSD 1.5.1 release work, 2026-10-26: IEHLIST output of the installed members compared with the directory read from load.xmit (inbox note)"
  - "ufsd v1.5.1 release notes, size row (read from the directory of the installed load library; the same reading of 1.5.0 gives the sizes of the 1.5.0 release page)"
  - "cc370 ld370/src/ld370.c: PDS2STOR read and written at user data offset 10"
verified_on: 2026-10-26
applies_to: [ufsd, mbt, cc370]
tags: [pds2stor, pds2, directory-entry, iehlist, load-module, module-size, xmit]
related: []
---

## The claim

The size of a load module in storage is in its PDS directory entry: **3 bytes at offset
10 of the entry's user data** (`PDS2STOR`). `IEHLIST LISTPDS` shows the user data in
groups of 5 bytes, so it is the first 3 bytes of the third group. `[tested]`

It is a storage requirement, not the size of the data set or of a file.

## Worked example

Members of `UFSD.LINKLIB`, UFSD 1.5.1 release candidate:

| Member | Hex | Bytes |
|---|---|---:|
| UFSD | 0258E0 | 153,824 |
| UFSDSSIR | 006E50 | 28,240 |
| UFSDCLNP | 00A960 | 43,360 |
| UFSFMT | 01B740 | 112,448 |

The values from `IEHLIST` on the installed members equal those read from the XMIT, and
the same method on the 1.5.0 `load.xmit` gave exactly the published 1.5.0 numbers.
`[tested]`

## Caveats

- Sizes depend on the build (compiler and C library level). A locally built candidate
  does not give the numbers of the CI release build. Read the sizes for a release page
  from the published `load.xmit`.
- At the time of the measurement `mbt package` wrote no `SHA256SUMS`, and hashes of a
  local build are not those of the release build.
