---
id: ECO-0046
title: Below OFTP 1.4 the date and time stamps are YYMMDD and HHMMSS — an EERP cannot be matched on the ten-digit 1.4 time
status: tested
platform: [mvs38j]
sources:
  - "RFC 2204 (OFTP 1.3): SFID and EERP date 6 characters YYMMDD, time 6 characters HHMMSS; RFC 5024: CCYYMMDD and HHMMSScccc, 'Extended Date and Time stamp' added in 1.4"
  - "mvslovers/oftpd#190 and #191, fix PR #193 (df8f2c9); internals/interop.md, rows of 2026-11-05 against Oftp4Net (throwaway MVS/CE container)"
  - "oftpd src/oftp#cmd.c (time_from6, oftp_erp_timeq), diff 03f7fba..df8f2c9"
verified_on: 2026-11-05
applies_to: [oftpd]
tags: [oftp, odette, eerp, sfid, timestamp, protocol-level, file-counter, ctr]
related: [ECO-0045, ECO-0047]
---

## The claims

1. **At level 4 (1.4) the virtual file date and time are `CCYYMMDD` and `HHMMSScccc`;
   at levels 2 (1.3) and 1 (1.2) they are `YYMMDD` and `HHMMSS`.** `[manual: RFC 2204,
   RFC 5024]` Level 5 (2.0) uses the long form as well.
2. **An implementation that keeps the long form in its own state must compare only the
   six-digit time with an EERP from a lower-level session.** The four counter digits
   do not travel. `[tested]`
3. **There is no file counter below 1.4.** Anything derived from it has no value
   there. `[tested]`

## The two OFTPD defects

- **#190:** OFTPD padded the short time with `0000` and compared all ten digits with its
  record, whose counter is not `0000`. It logged `OFTP214P ... EERP FOR UNKNOWN FILE`
  and the transfer stayed `SENT` for ever at levels 2 and 1, so `DISP=DELETE` never
  deleted and a relayed EERP was never passed back.
- **#191:** the receive-rule variable `%CTR` became `0000` for a 1.3 sender, although
  the documentation promised a refusal. `CTR.A` was accepted as `...C0000`.

Fixed together in PR #193 (`df8f2c9`): the comparison uses the session level, and
`%CTR` below 1.4 is refused with SFNA 01. Verified in a fresh container at levels 2, 1
and 4: `SENT`, then `DELIVERED` in the same session. `[tested]`

No OFTPD release contained the fix at the time of ingest; it is on the main branch.
