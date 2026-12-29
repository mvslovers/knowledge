# RAKF 1.2.x: the group in the ACEE comes from the USERS entry, not from the request

Measured 2026-12-28 on TK5 Update 5 (RAKF 1.2.x), in a throwaway container.
Touches ECO-0008 ("The requested group wins", TK5, 2026-08-14, and the open
point in its addition of 2026-10-22), MVS-SEC-0008 and MVS-SEC-0012.

**Two measurements on TK5 contradict each other, and the difference is not
explained.** Please keep both when this note is ingested.

## The two measurements

| Date | System | User, groups in `USERS` | Requested group | Group reported |
|---|---|---|---|---|
| 2026-08-14 | TK5, update level not recorded | `FTPD`, group `FTPD` | `USER` | `USER` (the requested one) |
| 2026-12-28 | TK5 Update 5 | `FTPD`, groups `FTPD` and `USER` | `USER` | `FTPD` (from the `USERS` entry) |

## 2026-12-28 in detail

A test program logged on without a password (`racf_login()` of LIBC/370,
RACINIT with `PASSCHK=NO`), read the group and the connected groups out of the
new ACEE, and asked for `READ` on `FACILITY SVC244`. `[tested]`

| User | Requested group | Group in the ACEE | Connected groups | `SVC244` READ |
|---|---|---|---|---|
| `HTTPD` | `USER` | `USER` | `USER` | 8 |
| `HTTPD` | `STARTED` | `USER` | `USER` | 8 |
| `HTTPD` | `FTPD` (has `READ`) | `USER` | `USER` | 8 |
| `HTTPD` | `ADMIN` (has `READ`) | `USER` | `USER` | 8 |
| `FTPD` | `USER` | `FTPD` | `FTPD USER` | 0 |

- `HTTPD` was in the group `USER` only. Requesting a group it is not connected
  to did not fail the logon, did not change the ACEE and granted nothing.
- `FTPD` was connected to the group it requested, and still got the group
  `FTPD` in the ACEE.

This is the behaviour MVS-SEC-0008 and MVS-SEC-0012 describe for RAKF 2.0.0.

## What the source says

`ICHSFR00` copies the group from the user's entry in the in-core table and does
not use the requested one:

```
         MVC   ACEEUSER,CBLKUSER   USERID
         MVC   ACEEGRP,CBLKGRP     GROUP
```

`[source: RAKF commit 534c817 (2022-09-02), SRCLIB/ICHSFR00.hlasm, label RACIACEE]`
The README in that commit has RAKF 1.2.6 as a release of October 2021. The
source was not compared with the module installed on either TK5 system.

## 2026-08-14: what is known

Recorded in <https://github.com/mvslovers/ftpd/issues/97>: with the line
`FTPD     FTPD              N` in `USERS` and FTPD requesting `USER`, "the
resulting ACEE was `FTPD/USER`". How the ACEE was read is not recorded.

One observation, which is not an explanation: the FTPD of that day wrote
`FTPD004I STC IDENTITY SET TO FTPD/USER VIA RACINIT` as a fixed text after any
successful logon. `[source: ftpd commit c72d60d, src/ftpd.c:209-213]` The
message therefore cannot show which group was in the ACEE. ECO-0008 lists
`FTPD004I` and a "group-connection test" as its sources for that day. Whether
the result rested on the message or on a look at the ACEE is not known.

## Open

- Why the two results differ. Candidates, none of them checked: another RAKF
  level on the TK5 system of August, or a result read from the message.
- To settle it: repeat the August case (`FTPD` in the group `FTPD` only,
  request `USER`) on a TK5 older than Update 5 and read `ACEEGRP` from the ACEE.

## What follows for our servers

- Do not rely on the requested group to confine a server. On the systems
  measured with the ACEE read directly (TK5 Update 5, RAKF 2.0.0), the `USERS`
  entry decides, so the group has to be right there. `[tested]`
- A startup message that prints the requested group does not show the group in
  effect. HTTPD's `HTTPD004I` does this:
  <https://github.com/mvslovers/httpd/issues/612>.

## Sources

- <https://github.com/mvslovers/httpd/pull/611> (security review with the table
  above)
- <https://github.com/mvslovers/ftpd/issues/97> (the measurement of 2026-08-14)
