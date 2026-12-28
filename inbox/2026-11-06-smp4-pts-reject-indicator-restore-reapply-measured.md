# SMP4: the REJECT indicator of the PTS SYSTEM entry decides whether RESTORE deletes a usermod for good; `DEL SYS REJECT` switches it off

Source: removal of usermod ZMG0003 (mvslovers/usermods, `zmg0003/`), a usermod with a full
`++MOD(IKJCT441)` on top of ZP60038, discussed with the TK5 maintainer, who pointed at "the SMPPTS
system entry". Measured 2026-11-05 and 2026-11-06.

Platform: SMP4 `HMASMP LVL 04.48`, own throwaway containers, each started fresh. Container results,
not stand results.

- TK5 image `ghcr.io/mvslovers/tk5@sha256:2e4210c4c2d21c9dfd31199139d7142cc3d2c6bf59...`
  (the same digest prefix as the TK5 Update 5 image in other inbox notes)
- MVS/CE, the default image of `mvsce-target`; digest not recorded in these runs

Job numbers are container-local.

Touches `MVS-SMP-0013`, which says the syntax to change these indicators is "not established" after
seven failed `REP` variants, and `MVS-SMP-0005`, which notes that RESTORE takes the MCS away.

## Ingested 2026-11-09 (see MVS-SMP-0017)

The `DEL SYS REJECT` / `ADD SYS REJECT` syntax and the `REJECT=YES`/`NO` RESTORE-and-re-APPLY
outcome were reproduced on TK5 with ZP60014 and ZP60038 and moved to `MVS-SMP-0017`. What follows
is the part not reproduced (ZMG0003 specifics, MVS/CE, SUP form, the instrument errors); the
manual quotation (GC28-0673-6) could not be checked, the manual was not at hand.

## Ingested 2026-12-28 (see MVS-SMP-0021)

The MVS/CE `HMA3022` case and the SUP form are recorded in `mvslovers/usermods` (`zmg0003/README.md`,
`zmg0003/test/results-package.txt`, 4f738a4) and moved to `MVS-SMP-0021`. Not found there, and not
checked: that the SUP and PRE forms give a line-identical IKJPTGT under `REJECT=NO`, and that the SUP
form installs RC 0 on a system without ZP60038.

## Instruments that answered wrongly on the way

- **`USERMODS` is a syntax error on APPLY**: `APPLY SELECT(...) USERMODS .` gives `HMA2033 ** SYNTAX ERROR IN
  CONTROL STATEMENT AT COL 32`, RC 12, while ACCEPT requires the operand (without it HMA3652). It came from
  our own first run; its APPLY results say nothing about SMP's behaviour.
- **The stored decks in `mvs38src/ptf/mvsce/ZP600*.mcs` cannot be received**: pulled over mvsMF in text
  mode, each object card is 4 bytes (`X'02'` and the tag). 440 cards in ZP60014, 28 in ZP60038. `mvsce-bin`
  holds no ZP6 members. A binary pull from SMPPTS is needed, and it must happen before a RESTORE under
  `REJECT=YES`.
- **A comparison script that discards the job's return code**: my first comparison had `EXEC` in its member
  list but only `SYS1.LPALIB` on SYSLIB, where `EXEC` does not live. AMBLIST answered `AMB108I EXEC NOT FOUND`
  and RC 8, and my script threw that away and printed "same as before install: True" from the IKJPTGT lines
  alone. Noticed through `LMOD=EXEC - LIBRARY=CMDLIB` in the SMP output; the RC 8 itself only when writing this
  note. IKJPTGT in those runs is listed and valid, `EXEC` was not compared there.

## Limits

- One run per case. Raw output of the items above is gone.
- `REJECT=NO` measured on TK5 only.
- The combined form, `DEL SYS REJECT` and RESTORE in one job, was not measured.
