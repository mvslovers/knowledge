# 3215-C console: input sent too early is lost (before Hyperion #893), and Z EOD sent while MVS writes went unanswered

Date: 2026-11-13/14. Source: project mvsce, CI runs of mvslovers/mvsce
(run 43497178311, logs artifact s2.log) and local runs.

## Measured

- **Hercules develop a742398 (before Hyperion #893, "queue console input
  until the guest has read it")**: the empty reply to `IEA101A` (NIP read on
  the 3215-C at 01F, MVS 3.7 starter system, second IPL of Jay Moseley's
  DLIB step) was entered right after the message appeared; Hercules showed
  `HHC00010A Enter '/' input for console 0:001F` only *after* the input.
  The input was lost and NIP waited for ever (no `$HASP426`). Once locally,
  once in mvsce CI (PR #9). Not seen with a29f6c48 or develop 5648e0e7,
  which contain #893.
- **Z EOD on a 3215-C, same second as JES2's last deallocation messages**
  (`IEF196I IEF285I SYS1.HASPACE KEPT` / `VOL SER NOS= SPOOL0.`), CI on
  a742398: Hercules echoed `z eod`, but no `IEE334I HALT EOD SUCCESSFUL`
  came within 300 s. Same sequence in an earlier shutdown of the same run
  worked. Not reproduced since the automation waits for 2 s without new
  console output before every operator command (upstream MVS/CE used a
  fixed `sleep(5)` at this point). Whether #893 alone covers this case
  is not measured.
