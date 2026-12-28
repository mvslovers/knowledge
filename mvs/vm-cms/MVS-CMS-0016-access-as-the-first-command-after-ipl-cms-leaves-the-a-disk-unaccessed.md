---
id: MVS-CMS-0016
title: If ACCESS is the first CMS command after IPL CMS, the A disk is not accessed
status: tested
platform: [vm370]
sources:
  - "Inbox note 2026-11-30: VM/370 CE V1R1.2 on the Ferrite emulator, a run with shadow files and a control run without"
verified_on: 2026-11-30
applies_to: []
tags: [vm370, cms, ipl, access, a-disk, automation]
related: [MVS-CMS-0001]
---

On VM/370 CE V1R1.2: when the first CMS command after `IPL CMS` is `ACCESS`, CMS
does not access the A disk. `[tested]` A control run without shadow files
behaves the same, so it is not caused by them.

A script that begins with `ACCESS` must access the A disk itself or issue
another command first. `[inferred]`
