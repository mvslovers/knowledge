# JES2 on MVS 3.8j: initiators and printers can only be read through $DI and $DU

Date: 2026-11-09. System: a long-lived MVS 3.8j test system with JES2 4.1. Found while building the INIT and PR panels of the SDSF clone (project `sdsf`, commits `3c7db66` and `6fcdb79`).

## Finding

JES2 keeps the state of its initiators (PITs) and printers (DCTs) in its own private address space. The checkpoint that a program reads with libc370's `jesopen()` holds the JQEs, JOT and JOEs, but neither initiators nor printers. MVS 3.8j has no cross memory, so another address space cannot read JES2's private storage.

The only way found is to issue the display command through SVC 34 (authorized, key 0) and read the answer from the master trace table:

- `$DI` for the initiators, `$DU,PRTS` for the local printers.
- After SVC 34 the answer takes some 100 ms to reach the table. The program polls it (`usleep(100000)`, re-read, at most about 3 s) and takes the `$HASP000` lines after the last echo of its command.
- Every display leaves the command and its answer in the system log. A user without the authority for SVC 34 (on the test system: no SVC 244) gets nothing.

## Answer formats, as they stand in the master trace table

The command echo, then one `$HASP000` line per initiator. The text starts after 24 columns of flags, time and job:

```
0000 17.00.21 STC 1162  $DI
8000 17.00.21           $HASP000    INIT  1 INACTIVE ******** C=A
8000 17.00.21           $HASP000    INIT  4 DRAINED  ******** C=DCBA
```

An active initiator names the job by its type and number, not by its name:

```
$HASP000    INIT  1 ACTIVE   JOB 2736 C=A
```

(measured with the job ZSWA, JOB02736, waiting for a reply in initiator 1).

`$DU,PRTS` gives two lines per printer. The second one is indented under the first, with no printer name. A value can have blanks before its comma (`C=6   ,STD`):

```
$HASP000 PRINTER1  00E INACTIVE F=STD1,OPER P=N R=LOCAL    C=6   ,STD
$HASP000                        T=0   ,STD S=Y LIM=0-* Q=A
$HASP000 PRINTER3  015 DRAINED  F=STD1,AUTOM P=N R=LOCAL    C=6   ,STD
$HASP000                        T=0   ,STD S=Y LIM=0-* Q=AJ
```

Not seen: an active printer (the code expects `JOB nnnn` after the status, as with an initiator), and remote printers (not part of `$DU,PRTS`).

## Consequences

- To read the answer, a consumer must:
  - tell its own answer from older ones by counting the echoes of the command before and after it is issued;
  - take a printer's second line only if it is indented. Any other `$HASP000` line in between, such as another console's answer, would otherwise be merged into the printer before it.
- For an active initiator, the job name, step and ASID have to be joined in from the JES2 queue (by type and number) and from the ASCB/CSCB chain.

## Source

Project `sdsf`, `src/isfpan.c` (`ask_jes2`, `read_init`, `read_pr`); log probe and `mbt target console TARGET -- '$DI1'` on 2026-11-09; tests `test/tso/inits.lua` and `test/tso/pr.lua`.
