---
id: MVS-SUP-0005
title: SVC 109 — NIP fills the ESR table from IGX000nn modules in SYS1.LPALIB at an IPL with CLPA
status: tested
platform: [mvs38j]
sources:
  - "Measurement of 2026-11-10 on a long-lived MVS 3.8j test system (read only), a TK5 container and an MVS/CE 3.0.0 container (ZESRCP JOB00034 to JOB00036, containers removed), recorded in the capture note of that date"
  - "mvslovers/sdsf (commit fbe3868), asm/igx00011.asm (header), src/isfauth.c (esr11_installed, sdsf_svc), internals/authorization.md (free code on TK5 and MVS/CE), internals/pitfalls.md (CLPA on MVS/CE)"
verified_on: 2026-11-10
applies_to: [sdsf]
tags: [svc, svc109, esr, igx000nn, extended-svc, lpalib, clpa, nip, scvtsvct, ipl]
related: []
---

## The claim

An extended SVC routine (ESR) of SVC 109 is installed by putting a load module named
`IGX000nn` (`nn` = the ESR code) into `SYS1.LPALIB` and IPLing once with `CLPA`. NIP
enters its LPA address into the ESR table. **No SVC table, ESR table or nucleus has to
be changed.** `[tested]`

The caller loads R15 with the code and issues `SVC 109`.
`[source: isfauth.c sdsf_svc]`

## The measurement

In an MVS/CE container, `IGX00014` was copied as `IGX00011` into `SYS1.LPALIB`:

| IPL | ESR table entry 11 |
|---|---|
| without CLPA | still the invalid-SVC routine |
| with `CLPA` | `00C6C8F8`, an LPA address |

For the copy, IEBCOPY went through a temporary PDS: the same data set name for input
and output is taken as a compress (`IEB134I`).

## Looking at the table

```
CVT+X'C8' -> SCVT
SCVT+X'84'            SCVTSVCT  -> SVC table
SVC table + 109*8 (X'368')       -> ESR table
ESR table: 8-byte entries (address, attributes), starting with code 0
```

Read-only from TSO (`TEST` runs nothing until `GO`):

```
TEST 'SYS1.LINKLIB(IEFBR14)'
LIST 10.%+C8%+84%+368% LENGTH(128) X
```

A code with no routine holds the address of the invalid-SVC routine (`00CCDC` on the
system read). A program can test for its own routine by comparing its entry with the
entry of code 0. `[tested]` `[source: isfauth.c esr11_installed]`

## Codes in use

`SYS1.LPALIB` of the three systems holds `IGX00013`, `IGX00014` (MF/1, `IRBMF...`),
`IGX00026` and `IGX00027` (TSO UADS access, `SYSIKJUA`). On the long-lived system
entries 13 and 14 held LPA addresses and all others up to 15 the invalid-SVC routine.
Code 11 was free on all three; sdsf now uses it. `[tested]`

## Getting a CLPA IPL on MVS/CE

MVS/CE answers `IEA101A` by itself with an empty reply, through a Hercules
automatic-operator rule, so a `CLPA` typed at the console comes too late. `[tested]`
Either put `CLPA,` into `SYS1.PARMLIB(IEASYS00)` and restart
`[source: sdsf internals/development.md]`, or remove the rule for that one IPL:

```
hao list                  rule 0: "input for console 0:0009" -> /
hao del 0
ipl 150                   reply: r 00,clpa
hao tgt input for console 0:0009
hao cmd /
```
