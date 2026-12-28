---
id: MVS-SUP-0023
title: MVS/CE nucleus CSECTs at run time are not at their link-map addresses — runtime bases and the words to read at a two-CPU stall
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-12: scan of a running MVS/CE 3.0.0 for CSECT eyecatchers, byte match of IEANUC01 text, offsets from the macros with as370 --sym"
verified_on: 2026-11-12
applies_to: [mvsce]
tags: [nucleus, ieanuc01, csect, eyecatcher, runtime-address, psa, lcca, ascb, tcb, dump, ieaveds0, ieavelk, ieavems0]
related: [MVS-SUP-0020, MVS-SUP-0021, MVS-SUP-0022]
---

## The point

NIP relocates the nucleus CSECTs; each has its own base. The addresses in
`IEANUC01`'s link map are **not** runtime addresses. `[tested]`

Two ways to get a base: scan storage for the CSECT eyecatcher, or match bytes
of the load module's text against storage (a sequence that occurs once, such as
`D500E02B102B` for the `CLC ASCBDP` in IEAVEMS0).

## Bases, MVS/CE 3.0.0 (the same at every IPL) `[tested]`

| CSECT | base | note |
|---|---|---|
| IEAVESVC | `00C960` | SVC FLIH +38 |
| IEAVTRCE | `00D3D8` | wait-entry trace at +1C4 |
| IEAVELK | `00D808` | lock manager; UZ37599 |
| IEAVEDS0 | `00EA58` | dispatcher, UZ30139; IEA0DS +1A; DS09 `F538`; DS092 `F56C`; wait LPSW `F19E`; task LPSW `F784` |
| IECVPST | `014820` | I/O post status, runs as an SRB |
| IGC001 (IEAVSY50) | `01DEA0` | WAIT and POST |
| IEAVEEXT | `0306E8` | external FLIH +1A; return to interrupted code `0308A4` |
| IEAVEPC | `0309C8` | |
| IEAVEIO | `031530` | I/O FLIH +1A |
| IEAVTRV | `045350` | |
| IEAVEAC0 | `04A5A8` | |
| IEAVEDR | `04C6D0` | the SIGP at `04C740` |
| IEAVERI / IEAVERP | `04C968` / `04CC68` | |
| IEAVETCL | `04E898` | |
| IEAVEMS0 | `04E118` | memory switch; UZ18157 with `ZA18849` |
| IEAVESC0 | `0541E8` | IEAVESC1 +16, IEAVESC2 +C6 |
| IEAVEPCR | `054760` | IEAVEFRE `054780` (3.0.0) |
| IEAVNIPM | `1E02C8` | NIP |

## Instructions to watch for the lost wakeup `[tested]`

| address | what |
|---|---|
| `00EAAE`, `00EC86`, `00EDA8` | LSMQ tests of the dispatcher (DS04, DSRT0173, the dequeue) |
| `00F538`, `00F56C`, `00F590` | DS09, DS092 (`CDS` on lock + suspend queue), DS093 |
| `00F19E` | the wait `LPSW` |
| `00DC18`, `00DC46` | IEAVELK: stores the suspend id; `CS` of the SSRB onto the LSMQ |
| `04E2BA`, `04E2D0` | IEAVEMS0: the `ZA18849` branch; the path that signals |

See `MVS-SUP-0020` and `MVS-SUP-0021`.

## Words to read (offsets in hex) `[source: macro expansions via as370 --sym]`

- **PSA:** `FLCCVT` 10, `PSAPCCAV` 208 (this CPU's PCCA), `PSALCCAV` 210,
  `PSATNEW` 218, `PSATOLD` 21C, `PSAANEW` 220, `PSAAOLD` 224, `PSASUP1` 228,
  `PSAEXPS1` 240, `PSAHLHI` 2F8.
- **LCCA:** `LCCASPN1` 20C, `LCCADSF1` 21C, `LCCADSF2` 21D (SRB mode 80, GSRB
  40, DSPL 20, DSRW 10).
- **ASCB:** `FWDP` 04, `SPL` 1C, `CPUS` 20, `ASID` 24, `DP` 2B, `TCBS` 7C,
  `LOCK` 80, `LSQH` 84.
- **TCB:** `RBP` 00, `FLGS4` 20, `TCBTCB` 74, `XSCT` F0, `AFFN` 112.
  **RB:** `OPSW` 10, `WCF` 1C.
- **CVT:** `TRACE` 190, `ASCBH` 234, `CSD` 294, `PCCAT` 2FC. `CVTLSMQ` points
  to `01D658`. `[tested]`
- **IEAVEDS0 constants** (pointers): `DSGSMQ` `F9D4`, `DSLSMQ` +4, `DSGSPL`
  +8, `DSDISPLK` `F9F8` (holds `000523A8`, the DISP lock word).

A healthy system waiting at `IEA101A`: master `ASCBLOCK` 0, `ASCBLSQH` 0, LSMQ
empty. `[tested]`

## Traps when reading

- X'014820' is IECVPST, not NIP code.
- The LPSW at `F784` dispatches a task; the wait LPSW is at `F19E`.
