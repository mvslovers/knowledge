# The CMS in the VM/370 CE image is Community Edition V1 R1.2 (not 1.1.2); the image tag 1.6.12 is not the CMS level

Source: CMS spike. cc370 PR #962 (commit `9d38eff`), `internals/vm-cms.md` (system description at the top);
cc370 PR #963 (commit `df7b828`), `internals/cms-module-format.md` (target product). Platform: own throwaway
container, 2026-12-01. Container result, not a stand result.

## Finding

- `q cmslevel` prints `VM/370 CMS Community Edition Version 1 Release 1.2`. The logon/IPL banner reads
  `VM Community Edition V1 R1.2`. Short form: **CMS V1 R1.2**.
- The image is `rosspatterson/vm370:1.6.12`, pushed 2026-09-20T23:24:10Z, digest
  `sha256:4806c35af52214432b08e5dfa0d0434065e4301814202a978196dc8446d59439`. **1.6.12 is the version of the image,
  not of CMS.** Earlier planning text named the level "1.1.2"; that is wrong, the measured level is 1.2.
- All results in `vm-cms.md` and `cms-module-format.md` are on this one level (the latter calls the base "VM/370 R6
  Community Edition V1 R1.2"). The socket measurements ran on the emulator Spinhawk 3.13+H0782 in the image; Hyperion
  only where stated.
- Features tied to the release (`cms-module-format.md` sections 9 and 17): no `RLDSAVE` in GENMOD (`INVALID OPTION`,
  RC 24); `SYM` cards are invalid and ignored by the loader.
- Manuals used for page references: the April 1981 (PLC 17) editions of the CMS Command and Macro Reference
  (GC20-1818-3), the CMS User's Guide (GC20-1819-2) and the CP Command Reference for General Users (GC20-1820-4).
  *CMS Program Logic* (SY20-0887) was not available.

## Not in this note

Licence and provenance of the IBM macro libraries: no legal assessment is made here; see maclib370#10.

## Setup facts of this image (as found)

In the guest `ipl cms` works; `ipl 190` fails with `DMSINI260T` at 15360K virtual storage (`vm-cms.md`). User MAINTC has
the A-disk 191 R/W, a 50-cylinder 3350 minidisk. Not recorded in the repository: how CP itself is started, and the
other users of the image.
