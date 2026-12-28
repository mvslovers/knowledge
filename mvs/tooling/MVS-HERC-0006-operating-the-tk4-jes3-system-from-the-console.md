---
id: MVS-HERC-0006
title: Operating the TK4- JES3 system from the console — the IEA101A reply, the warm start, the reader and the writer
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-30: TK4- JES3 system A on the Ferrite emulator"
verified_on: 2026-11-30
applies_to: []
tags: [tk4, jes3, operator, iea101a, iea305a, iat3011, iat3012, warm-start, reader, writer, ipl, console]
related: [MVS-HERC-0005]
---

Measured on the TK4- JES3 system under the Ferrite emulator. These are MVS and
JES3 commands; they were not tried under Hercules here.

## Start of the global (system A)

| Step | Enter |
|---|---|
| reply to `IEA101A` | `R 00,SYSP=J3` (a bare `SYSP=J3` gives `IEA305A`) `[tested]` |
| `IAT3011` | `R nn,W` for a warm start `[tested]` |
| `IAT3012` | `R nn,N` `[tested]` |
| then | `*S,JSS` — without it jobs are read but never scheduled `[tested]` |

## Reader and writer

- Reader 00C and printer 00E come up offline: `*V,00C,ON`, `*V,00E,ON`.
- The card reader DSP ends after each deck: `*CALL,CR,IN=00C` once **per deck**.
- Writer: `*CALL,WTR,OUT=00E,WC=(A)`. `[tested]` (all four)

JCL lines longer than 71 columns give `IEF618I`/`IEF621I` and
`IEF452I ... JOB NOT RUN - JCL ERROR`.
