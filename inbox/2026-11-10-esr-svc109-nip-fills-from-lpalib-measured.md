# MVS 3.8j: NIP fills the ESR table of SVC 109 from IGX000nn in SYS1.LPALIB

Date: 2026-11-10. Systems: a long-lived MVS 3.8j test system (read only), TK5 and MVS/CE in throwaway containers (`mvsce-target`, MVS/CE 3.0.0 image). Found while planning an SVC for the SDSF clone (project `sdsf`, issue #34, `internals/svc.md`).

## Finding

An extended SVC routine (ESR) for SVC 109 is installed by putting a load module named `IGX000nn` (nn = the ESR code) into `SYS1.LPALIB` and IPLing once with `CLPA`. NIP then puts its LPA address into the ESR table by itself. No SVC table, ESR table or nucleus has to be changed.

## Measurement

- SVC table: `SCVTSVCT` at SCVT+X'84' (CVT+X'C8' → SCVT). The entry of SVC 109 (+X'368', 8 bytes) points to the ESR table: 8-byte entries (address, attributes), starting with code 0.
- Read with TSO `TEST 'SYS1.LINKLIB(IEFBR14)'` and `LIST 10.%+C8%+84%+368% LENGTH(128) X` (TEST runs nothing until GO). On the test system: codes 13 and 14 hold LPA addresses (MF/1), all others up to 15 hold `00CCDC`, the invalid-SVC routine.
- In an own MVS/CE container: `IGX00014` copied as `IGX00011` into `SYS1.LPALIB` (IEBCOPY via a temporary PDS; same DSN for input and output is taken as compress, `IEB134I`). After an IPL without CLPA, entry 11 still held the invalid-SVC routine; after `ipl 150` with the reply `r 00,clpa`, it held `00C6C8F8`, an LPA address.
- MVS/CE answers `IEA101A` by itself through a Hercules automatic-operator rule (`hao list`: index 0, "input for console 0:0009" → `/`), i.e. an empty reply, no CLPA. For a CLPA IPL the rule was deleted (`hao del 0`), the reply given by hand, and the rule re-added (`hao tgt input for console 0:0009`, `hao cmd /`).

## Codes in use

`SYS1.LPALIB` on the test system, TK5 and MVS/CE alike has `IGX00013`, `IGX00014` (MF/1, `IRBMF...`), `IGX00026`, `IGX00027` (TSO UADS access, `SYSIKJUA`). Code 11 is free on all three systems.

## Source

Project `sdsf`, `internals/svc.md` (commit 9af0036); container jobs ZESRCP JOB00034/JOB00035 (failed attempts) and JOB00036 (copy, RC 0) in container `t0fa6ad` (removed); TK5 container `te4ddbc` (removed).
