---
id: MVS-SMP-0022
title: A usermod with a higher REWORK installs over the applied one without RESTORE — REJECT and RECEIVE, then APPLY; LIST CDS does not show the new rework date
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/usermods zmg0003/README.md at 4f738a4: ZP60038 REWORK(20261106) over the older ZP60038, throwaway TK5 and MVS/CE"
  - "Jay Moseley V8 sysgen with ZP60038 REWORK(20190727) applied, 2026-11-14: $INSTALL of REWORK(20261106), LIST CDS and SYS1.SMPPTS(ZP60038); build logs not kept, the note is the record of the run"
verified_on: 2026-11-14
verified_platforms: ["TK5", "MVS/CE", "Jay Moseley installMVS V8"]
applies_to: [brexx370]
tags: [smp, smp4, rework, usermod, reject, receive, apply, smppts, zp60038, hma3190, hma4081]
related: [MVS-SMP-0002, MVS-SMP-0017, MVS-SMP-0023, MVS-SMP-0005]
---

## The claims

1. **An applied, not accepted usermod is replaced by a higher `REWORK` of the same id with no
   `RESTORE`.** The install job's `REJECT` + `RECEIVE` step ends RC 04, the `APPLY` RC 0.
   `[tested]` The job always did the `REJECT` first; a `RECEIVE` without it was not tried
   (a SYSMOD already in the PTS is otherwise refused, MVS-SMP-0002).
2. **`LIST CDS` shows no rework date** for it; the member `SYS1.SMPPTS(<id>)` carries the
   `++USERMOD(...) REWORK(...)` line that is installed now. PTS member names are readable
   from the host (`dasdpdsu`). `[tested]` (V8 run)

## The evidence

```
++USERMOD(ZP60038) REWORK(20261106)        <- SYS1.SMPPTS(ZP60038) after the APPLY
```

`ZP60038` at this rework changes only `IKJCT441` in `IKJPTGT`. `[tested]` (usermods)

## Traps around it

- **A second usermod that already owns the element blocks the rework**: with `ZMG0003` applied,
  `APPLY` of the rework ends RC 12, `HMA3190` (`ZP60038` neither pre-requires nor supersedes the
  `RMID` `ZMG0003`). `[tested]`
- **An ACCEPT of the older level around a rework ends in errors in both orders** (`HMA2832` /
  `HMA3822`, `HMA2462` / `HMA2452`); see `zmg0003/README.md` before accepting. `[tested]`

The job's `REJECT` return code came with `HMA4081` in the TK5 run; its text is not recorded.

Container results, not stand results.
