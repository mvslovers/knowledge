# Postmortem: lost print lines on the MVS 3.7 starter system (Hercules raised a PCI twice)

Date: 2026-11-13/14. Project: mvslovers/mvsce (issue #7, PR #9, PR #10,
`internals/print-loss.md`). Upstream: SDL-Hercules-390/hyperion#906, PR #907
(merged 2026-11-14 as 7607b082). Related inbox note:
2026-11-14-hercules-pci-raised-twice-jes2-40-loses-24-print-lines-measured.md.

## Symptom

A full automated sysgen (Jay Moseley V8) stopped in stage S3:

```
ERROR: USERMODS: 158 steps ran, expected 159
```

In the starter system's 1403 file, about 30 lines after
`IEF236I ALLOC. FOR USERMODS HMASMP UMOD029` were missing, among them that
step's `IEF142I`; the next line was the step's `IEF374I`, so the step had
run. One run in about 19; the run before had changed the JES2 checkpoint
interval (patch 0003), which made that change the first suspect. The
maintainer remembered "problems with the sysgen" from earlier attempts.

## Environment

- macOS arm64; Hercules 4.10.0.11800 (ga29f6c48, local build), CI on
  Hyperion develop a742398 (Linux amd64 container).
- MVS 3.7 starter system (JES2 4.0) running the DLIB and sysgen jobs; the
  generated MVS 3.8j (JES2 4.1) for comparison.

## Wrong turns

1. **The JES2 checkpoint change (patch 0003).** It was the last change
   before the failure. Eight more S3 runs with it were clean. The real
   exclusion was structural: SYSGEN02's `&CKPTIME` builds the *generated*
   system's JES2, while USERMODS runs on the starter system. Lesson: check
   which system a parameter belongs to before measuring.
2. **"Glued" lines in the printer file** (`...CATALOGEDIEF285I`, nine per
   run) looked like corruption. They are overprint lines without a line
   feed (Jay's FAQ describes the effect) and occur in every run, failing or
   not. A detector counting them was noise.
3. **The evidence was overwritten.** The failing run's `prt00e.txt` was
   replaced by the next run before anyone looked. The driver now copies
   every session's printer files to `build/logs/`.
4. **Reproducing with the sysgen itself** (5 minutes per S3 run, about 5 %
   rate) would have taken days. A dedicated stress job did it in seconds:
   20,000 numbered lines (gaps measurable to the line), several Hercules
   instances in parallel (load raised the rate from about 8 % to over 80 %).
5. **`&PRTBOPT=NO` in the starter's JES2PARM** (single-buffered printer)
   only reduced the loss; JES2 4.0 kept using PCI. It showed the mechanism
   was PCI, not double buffering as such.
6. **Host CPU count.** Under Apple `container` the loss became
   deterministic (every third block of 24), and with 1, 2, 4 or 8 CPUs
   alike, so not a matter of cores. The trace there showed the same
   duplicate PCI as on the host.
7. **A hung IPL during the regression test looked like a side effect of
   the fix.** It was a different, already fixed Hercules bug: a742398
   predates Hyperion #893, and the empty reply to IEA101A reached the
   3215-C before NIP read it (`HHC00010A` came after the input). Rebuilding
   the fix on current develop separated the two.
8. **Hercules version** first looked like the variable (4.7.0, 4.9.1 and
   a742398 all lost lines in the container). The cause dates from 2013, so
   every version has it; the environment only changes the rate.

9. **A false regression report after the fix was merged.** The mvs-docker
   MVS/CE image build on GitHub's `ubuntu-24.04-arm` failed 3 of 3 times
   with `IEF402I INIT FAILED - CODE S40D` on Hercules 7607b082 (#907) and
   passed 2 of 2 on 5648e0e7, so #907 looked guilty; we asked upstream to
   revert, and it did (PR #909). A matrix of 8 builds per level then showed
   3 of 8 failures without #907 and 1 of 8 with it: the S40D is an older,
   sporadic problem of that build (mvs-docker#48). The revert request was
   withdrawn the same day. Lessons: five runs do not decide a sporadic
   failure, so measure both sides with enough runs *before* telling
   upstream; and the mechanism offered with the report ("the late raise
   moved the PCI after execution") was also wrong: `Queue_IO_Interrupt`
   leaves an already queued PCI in place, the second raise only rewrote it.

## Root cause

`channel.c` raised the PCI of a write CCW twice: at fetch, and again after
execution in the prefetch loop that determines the prefetched CCW limit
(every write CCW enters the prefetch table with its flags). `raise_pci`
replaces a PCI not yet presented, so the guest saw one or two interrupts
depending on timing. JES2 4.0 extends its printer channel program on PCI
and frees the 24-line group behind it; a second PCI made it treat one more
group as printed and start the next channel program one group too far.
The CCW trace (`t+00e`) showed it directly: two identical PCI CSWs (stat
X'0080', same CCW address) at every gap, and the missing lines in no CCW.

## Fix

Remove the raise in the prefetch loop; every fetched CCW, data-chained
prefetch entries included, already raises its PCI at fetch.
SDL-Hercules-390/hyperion PR #907 (commit 34c1bc40, merged as 7607b082;
reverted by PR #909 after the false regression report, re-application
requested on 2026-11-14).
Measured under load: 0 of 100 jobs complete before, 100 of 100 after, on
a742398 and on develop 5648e0e7; a full sysgen S1-S5 green with it.
mvsce pins 7607b082 (PR #10); mvs-docker's mvsce and tk5 images move to it
(mvs-docker PR #47).

## Extracted

- inbox: 2026-11-14-hercules-pci-raised-twice-jes2-40-loses-24-print-lines-measured.md
- inbox: 2026-11-14-3215c-console-input-lost-before-893-and-while-mvs-writes-measured.md
- mvsce: `internals/print-loss.md`; driver keeps printer files per session.
- Open: why JES2 4.1 (generated MVS 3.8j) is immune was not analysed.
