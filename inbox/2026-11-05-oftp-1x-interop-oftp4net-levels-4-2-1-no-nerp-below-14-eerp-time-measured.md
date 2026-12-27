# OFTP 1.x interop with Oftp4Net at levels 4, 2 and 1: no NERP below 1.4, EERP time format per level, partner quirks

Source: oftpd#50 (milestone 1.0.0), bugs oftpd#190 and #191, fix PR oftpd#193 (`df8f2c9`), log PRs #192/#194, 2026-11-05. Full session table: `oftpd/internals/interop.md`.
Platform: own throwaway MVS/CE container on the local machine (no stand), OFTPD built from `03f7fba` (before the
fix) and `df8f2c9` (after), partner Oftp4Net (MIT, .NET, image `ghcr.io/jskrobak/oftp4net:latest`, revision
`f9ca21d`, built 2026-10-14, plain TCP, Postgres, REST API). Container results, not stand results. No security
features (no TLS, no SECD, no CMS). The maintainer agreed to this inbox entry (2026-11-05). Scope is the ODETTE protocol and one implementation of it, not MVS internals.

## (a) There is no NERP below OFTP 1.4

**Finding.** Protocol level 4 (= OFTP 1.4) has the NERP; level 2 (1.3) and 1 (1.2) do not. Inside a session a refusal
is an SFNA or EFNA and works at every level. A NERP is something a *later* node sends about a file it relayed. OFTPD
sends one only as a relay; below 1.4 it drops it and logs `response 'N' not possible at this level`, so a 1.3
sender of a relayed file that fails further on is never told, and its item stays `SENT`.

**Evidence.** OFTPD as a node (`RELAY=Y`), Oftp4Net as sender S and as the next hop D (D refuses with SFNA 02):
level 4: OFTPD sent a NERP (reason 02) to S in a new session, Oftp4Net showed the item `NOT_DELIVERED`, "NERP from
... (02)", event `NerpReceived`. Level 2: nothing sent, Oftp4Net's item stayed `SENT`. A requirement of the form
"a failed file from a 1.3 sender gets a NERP" can only be met at 1.4 and above.

## (b) The EERP carries the short time stamp below 1.4, and the date/time fields differ per level

**Finding.** At level 4 both sides send `CCYYMMDD` and `HHMMSScccc` (the last four digits a counter); at levels 2 and
1 both send `YYMMDD` and `HHMMSS`. A sender that keeps the long form (`HHMMSScccc`) in its own state and compares it
with the EERP's `HHMMSS` never matches the EERP. OFTPD did exactly that: it logged `OFTP214P ... EERP FOR UNKNOWN
FILE`, and the transfer stayed `SENT` for ever at levels 2 and 1 (#190). Fix: pad the short time with `0000` before
comparing (#193).

**Evidence.** Before the fix, OFTPD to Oftp4Net at level 2 and level 1: Oftp4Net stored the file and sent its
EERP, OFTPD did not match it. After the fix (`df8f2c9`, fresh container): the same transfers at levels 2, 1 and 4 all
went `SENT`, then `DELIVERED` within the same session, Oftp4Net `CONFIRMED`. Oftp4Net to OFTPD at level 1: delivered,
md5 of the data set identical to the source.

## (c) A NERP after an EERP flips the sender's state

**Finding.** OFTPD has no check on this: a NERP for a file already `DELIVERED` (EERP received) turns it
`REJECTED`, "NERP received, reason 05". Whether that is right is open (not in KB; not checked against the protocol text).

**Evidence.** Level 4, Oftp4Net `POST /inbox/{id}/not-delivered` with reason 05 on a file whose EERP had gone.
Oftp4Net refuses the call (409) once the end response has been sent, so the status was reset by hand in its
database before the call; its NERP then arrived in the next session.

## (d) Oftp4Net behaviour worth knowing before the next interop test

- It answers an SSID with the identity of the **listener** that took the call. If the partner entry has an inbound
  identity set, a call to a second listener is answered with the wrong Odette ID and the caller ends the session
  (OFTPD: ESID 03).
- It sends the **one password of the partner entry on every listener**; the entry for a second listener on the
  caller's side needs that password, not the identity's own (otherwise ESID 04, `partner password does not match`).
- The release is set per partner (`ProtocolLevel` 5, 4, 2, 1); the session runs at the lower of the two. The SSID is
  61 bytes at every level, so one set of partner entries serves all levels.
- A T file sent to it arrives with CR-LF line ends (seen at level 4 and 2; 44 octets for a 3-line file).

## (e) Refusals (SFNA 01) below 1.4 with a receive rule

A rule that makes no valid data set name is refused with SFNA 01 retry N at every level (`OFTP224W ... RULE ... MAKES
NO VALID DATA SET NAME`); Oftp4Net marks the item `FAILED`, "Refused by partner (01)", and does not retry. A
`%CTR` counter in a rule is not available below 1.4; before #191 `CTR.A` was accepted as `...C0000` at level 2,
after the fix it is refused. A virtual file name over 8 characters per qualifier is shortened and a hyphen is kept
by OFTPD, so those do not give an SFNA.
