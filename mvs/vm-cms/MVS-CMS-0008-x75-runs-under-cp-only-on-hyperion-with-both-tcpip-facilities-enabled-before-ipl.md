---
id: MVS-CMS-0008
title: X'75' (TCPIP) runs from a CMS virtual machine under CP only on SDL Hyperion with both TCPIP facilities enabled before the IPL — Spinhawk, the emulator of the VM/370 CE image, lacks the opcode
status: tested
platform: [vm370]
sources:
  - "cc370 internals/vm-cms.md section 9, 'Sockets under CP' (cc370 PR #962, commit 9d38eff): measurements M1 to M6 of 2026-12-01 in throwaway containers; M2, M3 and M4 repeated by a second person from the recipe, M1, M5 and M6 not repeated. The logs log-m1 to log-m6 are kept with the spike's records, not in the repository"
  - "Emulators: Spinhawk (Hercules 3.13+H0782) in the image rosspatterson/vm370:1.6.12; SDL Hyperion 4.10.0.11783-SDL-DEV-ga7423980 from the image ghcr.io/mvslovers/mvsce:latest, started with the DASD files copied out of the VM/370 image"
  - "Read against vm-cms.md on 2026-12-07; the measurements were not repeated for this ingest. The Hyperion source lines quoted by the spike (opcode.c, facility.c, x75.c, tcpip.c) were not looked up again"
verified_on: 2026-12-01
applies_to: [libc370, httpd, ftpd, mbt]
tags: [vm370, cms, x75, tcpip, hyperion, spinhawk, facility, herc-tcpip-extension, herc-tcpip-prob-state, dmsitp141t, prog-0001, socket-table, logoff]
related: [MVS-CMS-0001, MVS-TCP-0001, MVS-TCP-0004, MVS-TCP-0005, MVS-TCP-0007]
---

## The claim

libc370's socket instruction X'75' (`TCPIP`, layout in `MVS-TCP-0001`) works from a CMS
virtual machine under CP. CP does not intercept it: a CMS machine runs in real problem
state, and with the facilities enabled the host executes the instruction directly. `[tested]`
(That CP does not look at the instruction is the reading of the measurements; CP source
was not available. In M4 the host's program-interrupt trace shows no interrupt at X'75',
and the repeat with the trace on around the start shows none either.)

It runs **only** when

1. the emulator is SDL Hyperion, **not Spinhawk**, and
2. both `HERC_TCPIP_EXTENSION` and `HERC_TCPIP_PROB_STATE` are enabled **before the IPL**.

Spinhawk (the emulator in the `rosspatterson/vm370:1.6.12` image, reporting Hercules
3.13+H0782) has no opcode 75 and no `facility` command. `[tested]`

## What was measured

| | Environment | Facilities | Result |
|---|---|---|---|
| M1 | Spinhawk, image unchanged | no `facility` command | Host: operation exception, code 0001. CMS: `DMSITP141T OPERATION EXCEPTION`, `PROG 0001` |
| M2 | Hyperion | none | Host program interrupt 0001. CMS: `DMSITP141T`, `PROG 0001` |
| M3 | same Hyperion | `HERC_TCPIP_EXTENSION` only | Host program interrupt **0002** (privileged operation). CP reflects it to CMS as **0001** (`DMSITP141T`) |
| M4 | same Hyperion | both | Works |
| M5 | same Hyperion | both | RECV of 400 bytes across a page boundary is correct (see below) |
| M6 | same Hyperion | both | Socket numbers are global to the emulator and survive LOGOFF (see below) |

After the start, `facility query` on Hyperion reports both facilities as
`Disabled for S/370`. The switch:

```text
HHC01603I facility enable HERC_TCPIP_EXTENSION
HHC00898W Facility( HERC_TCPIP_EXTENSION ) *Enabled for S/370
HHC01603I facility enable HERC_TCPIP_PROB_STATE
HHC00898W Facility( HERC_TCPIP_PROB_STATE ) *Enabled for S/370
```

`HERC_TCPIP_PROB_STATE` needs `HERC_TCPIP_EXTENSION` (message `HHC00890E` otherwise).
Both lines were in the `-r` file the emulator runs before the IPL
(`hercules -f hercules.conf -r x75.rc -d`). Enabling after the IPL was not measured.
Hyperion does not know the `HTTPPORT` statement of the image's `hercules.conf`; the runs
replaced it with the `HTTP ROOT`, `HTTP PORT` and `HTTP START` statements. `[tested]`

### What CMS sees when the instruction fails (M2)

```text
*** 0203AE PROG  0001 ==> 005000
DMSITP141T OPERATION EXCEPTION OCCURRED AT 0203AE IN ROUTINE USER PGM.
```

The second line appears after `#CP TRACE PROG` has stopped the machine and `BEGIN`
continues it. The host shows `PSW=07ED2000000203AA INST=75005000 TCPIP 0,0(0,5)`; the
program-old PSW points behind the 4-byte instruction (0203AE minus 4 is 0203AA).
`[tested]`

So a program on VM that calls `socket()` without the facilities **dies with a program
interrupt** at its first call instead of getting a return code in R15. A check would need
a pre-test (a single INITAPI under `STXIT PC`: suggestion, not tested). With only
`HERC_TCPIP_EXTENSION` the host raises 0002 and CMS still sees 0001 (M3); the step
between them is CP's and is derived, not seen. `[tested]` for the two numbers,
`[inferred]` for CP's part.

### M4: a probe that talks to a server

A probe written for the measurement (assembler on CMS, the register protocol of
libc370's `src/net/dyn75/@@75.c`; its source is not in this repository) opened a socket,
connected to the emulator's own HTTP server on the loopback interface, sent
`GET / HTTP/1.0` and read the answer. Return values: INIT R15=0, SOCKET socket 1, CONNECT
0 (the first CONNECT returned R4=-2, "not yet, call again", and the probe repeated it),
SEND 18, RECV 256 bytes starting `HTTP/1.0 200 OK`, CLOSE 0. The probe printed
`RESULT: HTTP OK`. RECV returned 256 because the probe asked for 256 and libc370 caps a
send or receive at 256 bytes per call (libc370 #154, #160). `[tested]`

The `Ready(31072);` at the end is an artefact of the probe (its `LM 14,12` reloads R15
from the save area), not a return code of the instruction (`MVS-CMS-0002`).

## Consequences for a server on VM

1. **One socket namespace for everybody.** Socket numbers, `Cerr[]` and `CerrGen` belong
   to the Hercules process, not to the CMS user (M6). INITAPI changes nothing, and nothing
   is cleaned up at LOGOFF. `x75leak` (the probe without CLOSE) got socket 1; after LOGOFF
   and a new LOGON the unchanged probe got socket **2**, twice. A leak by one user
   survives LOGOFF until the emulator ends. This is the shape of `MVS-TCP-0004` (shared
   error words) and `MVS-TCP-0007` (leaked conversations); under CMS several users can
   see each other's numbers. Two CMS users logged on at the same time were not measured.
   `[tested]`
2. **The restart path works here.** M5: RECV of 400 bytes into X'7FFF00' with the second
   page (X'800000') untouched. The host shows a page-translation exception 0011 at
   `INST=75006000` on `V:00800000` with `GR00=00000001 GR01=00000090`, so 0x90 bytes were
   still to copy: the instruction was interrupted after the first segment and restarted.
   The data at +256 and +384 were correct, R4 was 0x190 (400). This holds for this
   build only, which contains the upstream fix of `MVS-TCP-0005`; with the 256-byte cap it
   does not matter in practice. `[tested]`
3. **Polling.** R4=-2 means "wait, try again". The probe waited in a busy loop on STCK.
   `STIMER` or `WAIT` on CMS was not tested; a real server must settle that so that it
   does not burn the guest's CPU. `[assumed]`
4. **Blocking host calls.** If `connect()` or `recv()` block on the host, the emulated CPU
   stops, and with it every virtual machine (the mechanism of `MVS-TCP-0003`). Nothing
   blocked in the probe. **Not measured.**
5. **Files reach CMS through the card reader**, not `RECEIVE` (`MVS-CMS-0007`).

## Why the instruction does not get through without the facilities (source reading)

From Hyperion 4.10.0.11783-SDL-DEV-ga7423980. **The line numbers come from copies of the
source made at the time of the measurements. The copies are not tied to the commit, and
a comparison with the upstream repository at that commit has not been made. The restart
part of `x75.c` in the copy is the version before the upstream fix (Hyperion #884 and
#885); the binary contains the fix.** `[source]`

- `opcode.c:3772`: opcode 75, `TCPIP`, is registered for S/370, ESA/390 and
  z/Architecture.
- `facility.c:828-829`, `1268-1269`: the two facilities, `Disabled for S/370` after the
  start.
- `facility.c:4487-4491` and the macro at `3087-3120`: while `HERC_TCPIP_EXTENSION` is
  off, opcode 75 is replaced by an immediate program check. That is the **operation
  exception 0001** of M1 and M2.
- `facility.c:2929-2955`: `HERC_TCPIP_PROB_STATE` requires `HERC_TCPIP_EXTENSION`
  (`HHC00890E`).
- `x75.c:90`: `if (!FACILITY_ENABLED( HERC_TCPIP_PROB_STATE, regs )) PRIV_CHECK(regs);`.
  With only the extension facility the instruction ends in the **privileged-operation
  exception 0002** of M3.
- `tcpip.c:73-86` (`tcpip_init`, once per Hercules process), `257-260` (INITAPI is a
  no-op), `269` and `274` (GETERRORS, GETERROR return global state), `306-337` (SOCKET
  takes the first free entry of `Ccom_opn[]` across the whole process): all of that state
  belongs to the process. In the file as read no path closes a socket when a VM user logs
  off.

## Not verified

- Enabling the facilities after the IPL.
- Two CMS users at the same time; a blocking host call stopping all virtual machines;
  `STIMER` or `WAIT` instead of the busy loop.
- The CP mechanism that turns the host's 0002 into the guest's 0001 (derived).
- Why Spinhawk lacks opcode 75: measured (M1), but not checked against Spinhawk source.
- One of about eight M3 runs ended with `DMSFRE161T` and `ABEND 0F8` instead of
  `DMSITP141T`. Its log was lost and the abort did not recur in the repeats; it is not
  counted as a measurement.
