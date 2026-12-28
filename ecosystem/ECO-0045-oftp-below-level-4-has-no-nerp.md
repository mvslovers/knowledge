---
id: ECO-0045
title: There is no NERP below OFTP 1.4 — a sender at 1.3 or 1.2 is never told that a relayed file failed further on
status: tested
platform: [mvs38j]
sources:
  - "RFC 5024, section 1.2: the Negative End Response (NERP) is among the additions of ODETTE-FTP 1.4 over 1.3; RFC 2204 (OFTP 1.3) defines no NERP"
  - "mvslovers/oftpd internals/interop.md, rows of 2026-11-05 against Oftp4Net (throwaway MVS/CE container); oftpd#50"
  - "oftpd src/oftp#ses.c, speak(): 'response not possible at this level'; src/mvs/oftp#mon.c"
verified_on: 2026-11-05
applies_to: [oftpd]
tags: [oftp, odette, nerp, eerp, sfna, efna, protocol-level, relay]
related: [ECO-0046, ECO-0047]
---

## The claims

1. **The NERP exists from protocol level 4 (OFTP 1.4).** Levels 2 (1.3) and 1 (1.2)
   have only the EERP. `[manual: RFC 5024 §1.2, RFC 2204]`
2. **A refusal inside a session is an SFNA or an EFNA and works at every level.** A
   NERP is what a *later* node sends about a file it had already accepted and relayed.
   `[manual]`
3. **OFTPD sends a NERP only as a relay, and below 1.4 it drops it**, logs
   `response 'N' not possible at this level` and records
   `NERP passed on, or dropped below 1.4`. The 1.3 sender is never told, and its item
   stays `SENT`. `[tested]`

A requirement of the form "a failed file from a 1.3 sender gets a NERP" can only be met
at 1.4 and above.

## Evidence

OFTPD as a node (`RELAY=Y`), Oftp4Net as sender and as next hop; the next hop refuses
with SFNA 02:

| Sender level | What OFTPD did | At the sender |
|---|---|---|
| 4 | NERP (reason 02) to the sender in a new session | `NOT_DELIVERED`, "NERP from ... (02)" |
| 2 | nothing sent | item stays `SENT` |

## Open: a NERP after an EERP

OFTPD matched a NERP (reason 05) for a file that was already `DELIVERED` and turned it
into `REJECTED`; there is no check against that. `[tested]` Whether this is right was
not checked against the protocol text.
