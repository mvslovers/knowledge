# Set Sector with an out-of-range argument is a command reject (3880/3830), and MVS/CE 4.1 trips it on an emulated 3380

Date: 2026-11-18. Sources: IBM GA26-1661-9 *3880 Storage Control Description*
(Sep 1987); IBM GA26-1592-5 *Reference Manual for IBM 3830 Storage Control
Model 1 and IBM 3330 Disk Storage* (Nov 1976). Live trace on
the Ferrite S/370 emulator running MVS/CE 4.1 (mvslovers/ferrite).

## From the manuals (Set Sector, CCW X'23')

- **3880 storage control — GA26-1661-9 p. 4-16.** The storage director
  validates the single sector byte before acting. Valid arguments: 3330 &
  3350 = 0–127; 3340 & 3344 = 0–63; 3375 = 0–195; **3380 = 0–221**; plus 255
  (X'FF') for any device. "If the argument is not valid, the command is not
  executed. Channel end, device end, and unit check are presented as ending
  status." The unit check carries **command reject** — sense byte 0 bit 0 is
  set by "an invalid or incomplete argument transferred by a control command"
  (3380 sense chapter, Ch. 12, p. 12-1; identical wording for 3350 at Ch. 9
  p. 9-1 and 3330 at Ch. 8 p. 8-1).
- **Special values (same p. 4-16).** X'FF' = 255 is a valid no-op: channel
  end + device end, no positioning, orientation reset/destroyed. 0 =
  reconnect just before index. All valid values except 255 are adjusted for
  reselection delay.
- **3830 Model 1 / 3330 — GA26-1592-5 p. 29** states the out-of-range case
  verbatim: valid 0–127; "ARGUMENT > 127 < 255: Channel end, device end, and
  unit check presented in ending status. Command reject indicated in a
  subsequent Sense command." 255 = no-op, track orientation destroyed. The
  3330 track is divided into 128 sectors (0–127), same page. (Set File Mask
  is p. 28, Set Sector p. 29, Restore p. 30 — the rule is on p. 29, not a
  table spanning 28–29.)

So on a real 3880/3380, 3350, and 3830/3330 alike, an out-of-range non-255
Set Sector argument is a command reject (CE+DE+UC, sense 0 bit 0); the
"accepted / orientation lost" outcome belongs only to X'FF'. A genuine 3380
can never need a sector above 221: Set Sector is the record's angular
position on the track, and all 3380 models (standard/E/K) share the same
track length and the same 0–221 range (E/K add cylinders, not track
capacity) — GA26-1661-9 lists "3380 0-221" flatly.

## Measured (Ferrite + MVS/CE 4.1)

- On MVS/CE 4.1 the catalog path to PUB000 (3380 at device 180) issues Set
  Sector with sector **240 (X'F0')**. Ferrite's 3380 allows 0–221 and
  command-rejects 240 — spec-correct per the above. Console/hardcopy:
  `IEA000I 180,CMD,23,0E00,,,PUB000` and `IEC331I 028-002`.
- Surfaces upstream as an mvsMF deploy failure: `POST /restfiles/ds` of the
  XMIT staging dataset returns HTTP 500 `rc=900 category=8 reason=7 "Dynamic
  allocation Error"`. (NSF.LINKLIB on an explicit WORK00 allocates fine; the
  default-volume path that lands on PUB000 fails.)
- The same MVS/CE works on Hercules, which does **not** command-reject the
  out-of-range Set Sector (tolerates/clamps it). MVS/CE 4.1's PUB000 catalog
  path therefore depends on that emulator leniency. A genuine 3380 would
  reject 240 exactly as Ferrite does.

## Which version, and the root cause (resolved 2026-11-18)

Probed MVS/CE 3.1.0, 4.0.0, 4.1.0 with one method (same emulator binary and
config, only the volumes swapped; an IBMUSER.* allocation so the catalog chain
reaches UCPUB000 on PUB000 = dev 180; FERRITE_TRACE_IO=180, collecting every
Set Sector / CCW-23 argument to 180):

| release | Set Sector values to dev 180        | max | > 221 |
|---------|-------------------------------------|-----|-------|
| 3.1.0   | 5, 10, 12, 55, 58, 60, 101          | 101 | no    |
| 4.0.0   | 5, 23, 193, 195, 236, 238, 240      | 240 | yes   |
| 4.1.0   | identical to 4.0.0                  | 240 | yes   |

Same access pattern (n=49, same repeat counts) in all three — only the computed
sector values change. So the defect entered at 4.0.0 (the installMVS V7->V8
rebase) and is unchanged in 4.1.0.

Root cause (sysgen SMP-tape diff, controlled comparison, verified against the
artifacts): one constant in the device characteristics table. DVCOVNK
("overhead decrement, non-keyed", DVCT offset +08, built by SYSGEN macro
SGIEC0DT into CSECT IECZDTAB, mapped by IHADVCT2) changed 0 -> 32 for the 3380
(0 -> 34 for 3390, 0 -> 32 for 3375). A Rob Prins edit tagged @20231205 in Jim
Morrison's 3375/3380/3390 modulo-DASD usermods (M023xxx), carried in by the SMP
tape swap J90009 -> J90012 (commit f3dea88 "installMVS V8", = MVS/CE 4.0.0).
Everything else is byte-identical: base-3380 geometry (SECT=221, BPSEC=224,
TRKLN=47968) and the catalog DEFINE (jcl/mvs01.jcl DEFINE USERCATALOG UCPUB000
CYLINDERS(20)) and ICKDSF INIT (jcl/mvs00.jcl). So it is NOT a 3390-misID (the
earlier guess) and NOT a catalog-define change -- one overhead constant in the
running system's device table. A usermod was updated (not removed), and that
updated usermod carries the changed value.

## OVNK=32 is the CORRECT value, and the defect is 3380-specific

Per IBM z/OS DEVTYPE "Device characteristics information" (Table 4 / DEVTAB,
word 4 byte 0 = "block overhead, block without key"): the 3380's non-keyed
overhead IS 32 (0x20) and the 3390's IS 0. So MVS/CE 4.x's SGIEC0DT OVNK=32 for
the 3380 is the CORRECT value; 3.1's 0 was wrong. The overflow therefore appears
with the CORRECT overhead -> the root cause is NOT the OVNK constant Rob set but
the sector computation that USES it on the catalog path. The access-method RPS
path computes correctly on the 3380 (dense QSAM read maxes at 211, the right
formula); only the VSAM/catalog path (IGG0CLAG) overflows. So the faulty locus
is the modulo-DASD retrofit's catalog-path sector-conversion (IEC0SCR1 /
UTRKCALC as used by catalog management), which the correct non-zero overhead
exposes; the wrong 0 of 3.1 masked it. "Revert OVNK to 0" is therefore NOT a
clean fix (0 is the wrong DEVTAB value, breaks space calcs elsewhere).

Scope, measured watertight with one method (populate + LISTCAT ALL + allocations
on the device's user catalog, traced):
- 3380 (UCPUB000, OVNK=32): overflows -- 240 via the allocation path (= #56's
  238/240), 255 via the full LISTCAT. CONFIRMED.
- 3390 (UCPUB001, OVNK=34): does NOT overflow -- max 105, n=32962 Set Sector to
  dev 190, dense catalog, IDCAMS CC 0000. CLEAN. (The 3390's OVNK=34 is
  INTENTIONAL -- Rob Prins: it is used in UTRK3390, and in 3.8j the 3390 is a
  Model 1 on a 3990 Model 1. The modern z/OS Table-4 value 0 does not map to
  Jay's 3.8j usermod field, which is tuned for UTRKCALC/UTRK3390. So "wrong per
  IBM" was an error; the 3390 value is correct for 3.8j and the catalog stays
  in range with it.)
- 3375: untested (Ferrite has no 3375 device type; would need Hercules). Not
  automatic given the 3390 is clean -- the defect is geometry-specific, not
  "OVNK != 0". MVS/CE ships no 3375.
- 3350, 2314: non-modulo path, no OVNK -> unaffected.

3380 models AD4/AJ4/BD4/BJ4 (std), AE4/BE4 ("E"), AK4/BK4 ("K") differ only in
cylinder count; overhead, track length and sectors are identical across them.

## Still open

Exactly where in the catalog/VSAM RPS path the correct non-zero 3380 overhead is
mishandled (IEC0SCR1 vs IGG0CLAG's own use), traced line by line. Tracked in
ferrite #56 (open question 1). Ferrite accepting out-of-range Set Sector like
Hercules (ce14805, D74/H38) remains the right call regardless.
