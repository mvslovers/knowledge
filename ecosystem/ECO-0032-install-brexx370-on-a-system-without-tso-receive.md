---
id: ECO-0032
title: BREXX/370 3.1.0 on a system without TSO RECEIVE (Jay Moseley V8) — RECV370 restores the XMIT files from an unlabelled tape, the rest installs as documented
status: tested
platform: [mvs38j]
sources:
  - "Jay Moseley V8 sysgen (August 2025), 2026-11-14/15; build logs not kept, the note is the record of the run"
  - "brexx370 release v3.1.0, brexx370-3.1.0-dist.tar.gz: brexx370-3.1.0-inst.jcl restores six XMIT files with TSO RECEIVE"
  - "MVS-sysgen/sysgen README.md at 229f63d (NJE38 TRANSMIT/RECEIVE installed before BREXX)"
verified_on: 2026-11-15
verified_platforms: ["Jay Moseley installMVS V8"]
applies_to: [brexx370, mvs-docker]
tags: [brexx, brexx370, install, recv370, receive, xmit, tape, v8, lnklst, zmg0001, region]
related: [MVS-SMP-0023, MVS-LNK-0007, MVS-SMP-0021]
---

## The claims

- **V8 has no TSO `RECEIVE`.** The release's `inst.jcl` uses it for its six XMIT files.
  `RECV370` (`SYSC.LINKLIB`, SYSCPK volume) restores them from an unlabelled tape (FB 80,
  BLKSIZE 3120): all six steps RC 00, then RECV, APPLY CHECK, APPLY RC 00 and the accept job
  RC 00. `[tested]`
- **`BREXX.LINKLIB(******)` in `LNKLST00` works** (V8 has `MS00100`, MVS-LNK-0007): after an
  IPL `PGM=BREXX` without `STEPLIB` prints `BREXX/370 V3R1M0 (Nov  6 2026)`. `[tested]`
- **`ZMG0001`**: the `REJECT` step of `$INSTALL` ends RC 12 on a system that never had it;
  RECEIVE and APPLY CHECK 00, `ZMG01AP` 00, `ZMG0001 REC APP`; `%HELLO` in batch TSO
  (`IKJEFT01`, `SYSEXEC` DD) runs a `/* REXX */` member. `[tested]` Accept `UY16532` first
  if it is to be removable (MVS-SMP-0021).
- **A batch BREXX step without `REGION` abended 106-C** (`MODULE ACCESSED BREXX`), with
  `REGION=8192K` it ran. The same rerun also fixed the test's in-stream data, so the region
  is the likely cause, not an isolated one. `[assumed]`
- **A job's tape mount goes to the next free drive** while the previous job's tape is still on
  the first one (`IEF233A M 101` after a job used 100). Seen in the same runs. `[tested]`
