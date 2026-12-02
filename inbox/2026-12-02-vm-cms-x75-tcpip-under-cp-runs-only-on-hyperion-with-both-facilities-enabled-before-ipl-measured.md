# TCP/IP instruction X'75' from CMS under CP: runs only on SDL Hyperion with both facilities enabled before the IPL; Spinhawk (VM/370 CE image) has no such opcode

Source: CMS spike MVS-2249, part MVS-2253 (Paperclip), measurements M1 to M6 written up by the technical-writer session
in cc370 PR #962 (draft, `spike/vm-cms`, head `9d38eff`), `internals/vm-cms.md` section 9. Logs `log-m1` to `log-m6` are
kept with the records of the spike, not in the repository. M2, M3 and M4 were repeated by a second person from the
recipe (same host interrupt, same guest `PROG 0001`, same console output for M4); M1, M5 and M6 were not repeated.
Platform: throwaway containers, 2026-12-01. Container results, not stand results.

## Finding

libc370 reaches the host's TCP/IP through the instruction X'75' (`TCPIP`; see `libc370/src/net/dyn75/@@75.c`). Question:
does it run from a CMS virtual machine under CP?

- **Yes, but only on SDL Hyperion, and only if both facilities `HERC_TCPIP_EXTENSION` and `HERC_TCPIP_PROB_STATE` are
  enabled before the IPL.** `HERC_TCPIP_PROB_STATE` needs `HERC_TCPIP_EXTENSION` (message `HHC00890E` otherwise).
- **Spinhawk**, the emulator in the VM/370 CE image (`rosspatterson/vm370:1.6.12`; reports Hercules version 3.13+H0782),
  **does not have the opcode** and has no `facility` command.
- CP does not intercept the instruction: the host's program-interrupt trace shows no interrupt at X'75' in M4, and the
  repeat with the trace on around the start shows none either. The reason, as far as measured: a CMS virtual machine
  runs in real problem state under CP; with the facilities enabled the host executes the instruction directly. That CP
  does not look at the instruction is the reading of the measurements; CP source was not available.

## Evidence

| Run | Environment | Facilities | Result |
|---|---|---|---|
| M1 | Spinhawk, image unchanged | none (there is no `facility` command) | host: operation exception 0001; CMS: `DMSITP141T OPERATION EXCEPTION`, `PROG 0001` |
| M2 | Hyperion 4.10.0.11783-SDL-DEV-ga7423980 | none | host program interrupt 0001; CMS: `DMSITP141T`, `PROG 0001` |
| M3 | same Hyperion | `HERC_TCPIP_EXTENSION` only | host program interrupt **0002** (privileged operation); CP reflects it to CMS as **0001** (`DMSITP141T`) |
| M4 | same Hyperion | both | works |
| M5 | same Hyperion | both | RECV of 400 bytes across a page boundary correct |
| M6 | same Hyperion | both | socket numbers are global to the emulator and survive LOGOFF |

- After the start `facility query` reports both facilities `Disabled for S/370`; they were enabled in an `-r` script run
  before `ipl`:

  ```
  facility enable HERC_TCPIP_EXTENSION
  facility enable HERC_TCPIP_PROB_STATE
  ```

  Enabling after the IPL was not measured. Hyperion does not know the image's `HTTPPORT` statement; the runs used
  `HTTP ROOT`, `HTTP PORT 8038`, `HTTP START`.
- M2 failure: console `*** 0203AE PROG  0001 ==> 005000`, then `DMSITP141T OPERATION EXCEPTION OCCURRED AT 0203AE IN
  ROUTINE USER PGM.` Host: `PSW=07ED2000000203AA INST=75005000 TCPIP 0,0(0,5)`.
- M4: a probe on CMS opened a socket, connected to the emulator's own HTTP server, sent `GET / HTTP/1.0` and read the
  answer: INIT R15=0, SOCKET -> socket 1, CONNECT -> 0 (after one `R4=FFFFFFFE` = -2, "not yet, call again"), SEND ->
  18, RECV -> 256 bytes starting `HTTP/1.0 200 OK`, CLOSE -> 0; `RESULT: HTTP OK`. RECV returns 256 because the probe
  asks for 256 and libc370 caps a send or receive at 256 bytes per call (libc370#154 and #160).
- The probe repeats the register protocol of `@@75.c`: parameter list in R0 to R9, two-step call (R3=0 sends the
  request, R3=1 fetches the result, R4=-2 means wait and repeat), instruction words `75005000` and `75006000`.

## Consequences found (for an HTTPD on VM)

1. Without the facilities CMS gets a program interrupt (`PROG 0001`, `DMSITP141T`), not an error code in R15; a server
   dies at its first `socket()`. A pre-test (one INITAPI call under `STXIT PC`) is a suggestion, not tested.
2. One socket namespace for everybody: the table is global per Hercules process (M6: a socket opened by `x75leak` and
   not closed survives LOGOFF; the next logon gets socket 2). Two CMS users at the same time were not measured.
3. M5: under CP the host copies through CP's shadow page tables; RECV of 400 bytes to X'7FFF00' with the second page
   untouched gave a page-translation exception 0011 at the instruction, which restarted correctly; data and R4 (0x190)
   were right. Holds for this build only.

## Source reading that explains it (Hyperion copy of the source, not tied to the commit)

Opcode 75 is registered for S/370 in `opcode.c`; while `HERC_TCPIP_EXTENSION` is off, `facility.c` replaces it by an
immediate program check (the 0001); `x75.c` does `PRIV_CHECK` unless `HERC_TCPIP_PROB_STATE` is enabled (the 0002 of
M3). The line numbers in the spike text come from copies made at the time, and the restart part of the copy predates
the upstream fix (Hyperion issues #884 and #885); the binary contains the fix.

## Not verified

Enabling the facilities after the IPL; why Spinhawk lacks the opcode (a hypothesis about its opcode table, not checked
against Spinhawk source); the CP step that turns the host's 0002 into the guest's 0001 (derived, not seen); `STIMER`/
`WAIT` instead of the STCK busy loop; whether a blocking host call stops all virtual machines. One of about eight M3
runs ended with `DMSFRE161T` and `ABEND 0F8`; its log is lost and it is not counted.
