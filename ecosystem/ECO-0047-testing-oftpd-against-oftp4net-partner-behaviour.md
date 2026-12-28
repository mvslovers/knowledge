---
id: ECO-0047
title: Testing OFTPD against Oftp4Net — partner behaviour that makes a session fail or look wrong without an OFTPD defect
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/oftpd internals/interop.md, rows and notes of 2026-11-05; Oftp4Net image revision f9ca21d (built 2026-10-14), plain TCP, throwaway MVS/CE container; no security features"
  - "The SSID length and the CR-LF octet count are also in the inbox note of the runs"
verified_on: 2026-11-05
applies_to: [oftpd]
tags: [oftp, odette, oftp4net, interoperability, ssid, esid, sfna, test-partner]
related: [ECO-0045, ECO-0046]
---

## Why this partner

Oftp4Net (free, MIT, .NET, runs as a container with its database, REST API) speaks the
1.x levels. The level is set per partner (`ProtocolLevel` 5, 4, 2 or 1), and a session
runs at the lower of the two. The SSID is 61 bytes at every level, so one set of
partner entries serves all of them.

## Behaviour to know before the test `[tested]`

- **It answers an SSID with the identity of the listener that took the call.** If the
  partner entry has an inbound identity set, a call to a second listener is answered
  with the wrong Odette ID, and OFTPD ends the session (ESID 03).
- **It sends the one password of the partner entry on every listener.** OFTPD's entry
  for a second listener needs that password, not the identity's own (otherwise
  `partner password does not match`, ESID 04).
- **A T file arrives at Oftp4Net with CR-LF line ends.**
- **It does not retry an SFNA 01 retry N refusal**: the item is `FAILED`, "Refused by
  partner (01)".
- **Its `not-delivered` call is accepted only while no end response has been sent**
  (409 afterwards), and the NERP goes out in the next session. In a normal run the EERP
  leaves in the same session as the file, so testing a late NERP needs the status put
  back in its database by hand.

## Provoking an SFNA with an OFTPD receive rule

A rule that yields no valid data set name is refused with SFNA 01 retry N at every
level (`OFTP224W ... MAKES NO VALID DATA SET NAME`), for example a `%Qn` qualifier that
starts with a digit. A virtual file name with a qualifier over 8 characters, or with a
hyphen, does **not** provoke one: OFTPD shortens the qualifier and keeps the hyphen,
and both are valid. `[tested]`
