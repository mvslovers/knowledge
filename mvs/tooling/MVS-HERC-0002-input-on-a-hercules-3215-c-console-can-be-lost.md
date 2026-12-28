---
id: MVS-HERC-0002
title: A line entered on a Hercules 3215-C console can be lost without MVS ever seeing it — too early for NIP's read, or while MVS is writing
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-11-14: CI runs of the mvsce project (run 43497178311, log s2.log) and local runs, 2026-11-13/14, as cited by the note"
  - "SDL-Hercules-390/hyperion PR #893 (con1052c.c: queue console input until the guest has read it, merged 2026-10-20), description read at ingest"
  - "con1052c.c on hyperion develop (HHC00008W, HHC00016W), read at ingest"
  - "Commit ancestry checked at ingest with the GitHub compare API: a29f6c48 and 5648e0e7 contain #893, a742398 does not"
verified_on: 2026-11-14
applies_to: [mvsce]
tags: [hercules, console, 3215, 3215-c, operator-command, attention, hhc00010a, hhc00008w, iea101a, z-eod, automation, hang, ipl]
related: [MVS-HERC-0001]
---

## Observed

On Hercules develop `a742398`, which is before PR #893:

- **The empty reply to `IEA101A` was lost.** NIP's read on the 3215-C at 01F
  (MVS 3.7 starter system) had not been issued when the reply was entered:
  Hercules showed `HHC00010A Enter '/' input for console 0:001F` only *after*
  the input. NIP waited for ever (no `$HASP426`). Once locally, once in CI.
  `[tested]` Not seen with `a29f6c48` or `5648e0e7`, which contain #893.
- **`z eod` went unanswered.** Entered in the same second as JES2's last
  deallocation messages; Hercules echoed it, but no `IEE334I HALT EOD
  SUCCESSFUL` came within 300 s. The same sequence had worked in an earlier
  shutdown of the same run. `[tested]` (one occurrence) That an attention was
  rejected while MVS was writing is the likely cause; it was not traced.
  `[inferred]`

## What PR #893 changes, and what it does not

From the PR's description `[source: hyperion #893]`:

- Input lines are queued per device (16) instead of overwriting one buffer.
  Before, a second line entered before the first was read replaced it.
- An attention rejected because the guest is writing to the console is
  retried, and if that fails it is presented with the ending status of the
  next channel program.
- **A line typed ahead of a guest that is not ready for it is still dropped:**
  an attention unanswered after 2 seconds and no longer pending counts as
  ignored (MVS ignores one during NIP), and its line is discarded with
  `HHC00008W`. A line arriving at a full queue is discarded with `HHC00016W`.

The released versions up to 4.9.1 do not contain #893. Whether #893 alone
prevents the `z eod` case has not been measured.

## Automating the console

- Enter a NIP reply only after the read is there (`HHC00010A`, or the device
  wait it stands for), not as soon as the message appears. `[inferred]`
- Before each operator command, wait until the console has been quiet for
  about 2 seconds. With this the `z eod` case did not recur. `[tested]` A fixed
  sleep (upstream MVS/CE used `sleep(5)` at that point) does not test for it.
- Watch the log for `HHC00008W`.
