---
id: PM-2026-007
title: Lost print lines on the MVS 3.7 starter system — Hercules raised a PCI twice
status: tested
platform: [mvs38j]
sources:
  - "Inbox postmortem 2026-11-14 (mvsce project: issue #7, PRs #9 and #10, internals/print-loss.md, as cited by the note)"
  - "SDL-Hercules-390/hyperion #906, #907, #909, #910 and mvslovers/mvs-docker #47, #48, read at ingest"
verified_on: 2026-11-14
applies_to: [mvsce, mvs-docker]
tags: [postmortem, hercules, pci, jes2, printer, lost-output, sysgen, sporadic-failure, false-regression]
related: [MVS-HERC-0003]
---

## Symptom

A full automated sysgen (Jay Moseley V8) stopped in stage S3:

```
ERROR: USERMODS: 158 steps ran, expected 159
```

In the starter system's 1403 file about 30 lines after
`IEF236I ALLOC. FOR USERMODS HMASMP UMOD029` were missing, among them that
step's `IEF142I`. The next line was the step's `IEF374I`, so the step had run.
One run in about 19.

## Environment

macOS arm64 with Hercules 4.10.0.11800 (`a29f6c48`), CI on Hyperion develop
`a742398` (Linux amd64 container). MVS 3.7 starter system (JES2 4.0) for the
DLIB and sysgen jobs, the generated MVS 3.8j (JES2 4.1) for comparison.

## Wrong turns

1. **The last change before the failure**, a JES2 checkpoint interval. Eight
   more runs with it were clean. The real exclusion was structural: that
   parameter built the *generated* system's JES2, while the failing step ran on
   the starter system. Check which system a parameter belongs to before
   measuring.
2. **Glued lines** in the printer file (`...CATALOGEDIEF285I`, nine per run)
   looked like corruption. They are overprint lines without a line feed and
   occur in every run.
3. **The evidence was overwritten** by the next run before anyone looked. The
   driver now keeps every session's printer files.
4. **Reproducing with the sysgen itself** (5 minutes per run, about 5 %) would
   have taken days. A stress job did it in seconds: 20,000 numbered lines, so a
   gap is measurable to the line, and several instances in parallel (load
   raised the rate from about 8 % to over 80 %).
5. **`&PRTBOPT=NO`** only reduced the loss. It showed that the mechanism was
   PCI, not double buffering as such.
6. **Host CPU count.** Under Apple `container` the loss was deterministic with
   1, 2, 4 or 8 CPUs alike.
7. **A hung IPL in the regression test** looked like a side effect of the fix.
   It was another, already fixed Hercules bug (the lost console reply,
   `MVS-HERC-0002`). Rebuilding the fix on current develop separated the two.
8. **The Hercules version** looked like the variable. The cause dates from
   2013; the environment only changes the rate.
9. **A false regression report after the fix was merged.** An arm64 image build
   failed 3 of 3 times with `IEF402I ... FAILED - CODE S40D` with the fix and
   passed 2 of 2 without it, so the fix was reverted upstream on request. Eight
   builds per level then gave 3 of 8 failures without the fix and 1 of 8 with
   it: an older, sporadic failure (mvs-docker#48). The revert was reverted the
   same day (#910). Five runs do not decide a sporadic failure: measure both
   sides often enough *before* telling upstream. The mechanism offered with the
   report was wrong too.

## Root cause

Hercules' `channel.c` raised the PCI of a write CCW at fetch and again after
execution. JES2 4.0 counts PCIs to free printed groups of 24 lines, so a second
one made it skip a group. The CCW trace showed it directly: two identical PCI
CSWs at every gap. Details in `MVS-HERC-0003`.

## Fix

SDL-Hercules-390/hyperion #907 removes the second raise (on develop since #910).
Under load: 0 of 100 jobs complete before, 100 of 100 after; a full sysgen
passed. The mvsce and tk5 container images moved to `7607b082` (mvs-docker #47).
Open: why JES2 4.1 is immune.

## Extracted

`MVS-HERC-0002`, `MVS-HERC-0003`.
