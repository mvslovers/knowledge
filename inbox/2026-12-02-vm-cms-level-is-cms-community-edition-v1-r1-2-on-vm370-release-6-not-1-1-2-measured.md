# The CMS in the VM/370 CE image is Community Edition V1 R1.2 (not 1.1.2); the image tag 1.6.12 is not the CMS level

Source: CMS spike MVS-2249 (Paperclip): MVS-2250 result and `macro-provenance` (MVS-2258), MVS-2251 result, MVS-2252
result and `internals/cms-module-format.md` (cc370 PR #963, head `df7b828`). cc370 PR #962 (head `9d38eff`),
`internals/vm-cms.md` section 0. Platform: own throwaway container, 2026-12-01. Container result, not a stand result.

## Finding

- `q cmslevel` prints `VM/370 CMS Community Edition Version 1 Release 1.2`. The logon/IPL banner reads
  `VM Community Edition V1 R1.2`. Short form: **CMS V1 R1.2**.
- The image is `rosspatterson/vm370:1.6.12`, pushed 2026-09-20T23:24:10Z, digest
  `sha256:4806c35af52214432b08e5dfa0d0434065e4301814202a978196dc8446d59439`. **1.6.12 is the version of the image,
  not of CMS.** The task text of the spike named "1.1.2"; the measurement says 1.2. The plugin sketch (MVS-2253, rev. 3)
  still carries "CE 1.1.2" twice (section 5 step 1, in the parenthesis on `READCARD`/`RECEIVE`, and in the open points).
- All spike results are on this one level: the primer and macro provenance (MVS-2250), `-mcms` and Hello World
  (MVS-2251), the MODULE format (MVS-2252, which calls the base "VM/370 R6 Community Edition V1 R1.2") and the socket
  measurements (MVS-2253, emulator Spinhawk 3.13+H0782 in the image; Hyperion only where stated).
- Features tied to the release (measured in MVS-2252): no `RLDSAVE` in GENMOD (`INVALID OPTION`, RC 24), `SYM` cards are
  invalid and ignored.
- Manuals used for page references: the April 1981 (PLC 17) editions of the CMS Command and Macro Reference
  (GC20-1818-3), the CMS User's Guide (GC20-1819-2) and the CP Command Reference for General Users (GC20-1820-4).
  *CMS Program Logic* (SY20-0887) was not available.

## Not in this note

Licence and provenance of the IBM macro libraries: see the document `macro-provenance` on MVS-2258 (quotes found with the
image, options for where to keep macros). The spike makes no legal assessment; the board decides (MVS-2249).

## Setup facts of this image (as found)

CP is IPLed by hand from device 6A1 (MVS-2250 result); in the guest `ipl cms` (`ipl 190` fails with `DMSINI260T`,
15360K virtual storage). Users MAINTC (A-disk 191 R/W, 50-cylinder 3350), MAINT, OPERATOR. `NAMES` is a CMS command.
