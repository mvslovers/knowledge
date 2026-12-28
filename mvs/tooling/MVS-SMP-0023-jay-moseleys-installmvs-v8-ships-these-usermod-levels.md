---
id: MVS-SMP-0023
title: Jay Moseley's installMVS V8 — MS00100 at REWORK 20230906, ZP60038 at 20190727, ZP60017 without rework, UY16532 applied and not accepted
status: source
platform: [mvs38j]
sources:
  - "Jay Moseley mvsInstallationResources.tar.gz, 'Updated August 2025' on his installMVS V8 prerequisites page, MD5 129898e0f0881078448358553bc6b4c1 (downloaded and checked 2026-12-28): tape/usermods.het members MS00100, ZP60014, ZP60017, ZP60038; tape/ptfs.het ++PTF(UY16532); jcl/sysgen06.jcl, jcl/usermods.jcl"
  - "SMP LIST of a system generated from it, 2026-11-13; log not kept, the note is the record"
  - "MVS-sysgen/sysgen at 229f63d: README.md, usermods/MS00100.jcl, usermods/ZP60017.jcl, usermods/ZP60038.jcl; commit f3dea88 'Update the sysgen to Jay Moseley's installMVS V8'"
verified_on: 2026-12-28
applies_to: [mvs-docker, brexx370]
tags: [sysgen, installmvs, v8, jay-moseley, mvs-ce, ms00100, zp60038, zp60017, uy16532, usermods, smp]
related: [MVS-LNK-0007, MVS-SMP-0022, MVS-SEC-0014, ECO-0032]
---

## On the V8 tapes

| SYSMOD | Level on V8 | How V8 installs it |
|---|---|---|
| `MS00100` | `REWORK(20230906)`, the MCS text of Rob Prins' download | received and applied by `usermods.jcl` |
| `ZP60038` | `REWORK(20190727)` | usermod job |
| `ZP60017` | no `REWORK` | usermod job |
| `UY16532` | PTF on `ptfs.het` | applied by `sysgen06.jcl` as a prerequisite of `ZP60014`; not accepted |

`[source]` `LIST` on a generated system: `UY16532 TYPE = PTF, STATUS = REC APP`, not `ACC`.
`[tested]` `ACCEPT SELECT(UY16532)` there ends RC 04. `[tested]`

Rob Prins' November 2026 packages of `ZP60038` (`REWORK(20261106)`) and `ZP60017`
(`REWORK(20261108)`) are higher than V8's (MVS-SMP-0022).

So a V8 base already holds the 2023 `MS00100`, and no older level of that id can be in the
PTS first.

## MVS/CE built from V8

MVS-sysgen/sysgen (MVS/CE) moved to V8 on 2026-11-16. Its `README.md` at 229f63d says step 5
applies `MS00100`, `ZP60038` at 20261106 and `ZP60017` at 20261108, and step 10 accepts
`UY16532` before `ZMG0001`. `[source]` No such image was inspected. MVS/CE 3.0.0 statements
elsewhere in this KB (no `MS00100`, `UY16532` not accepted) do not carry over to it.
