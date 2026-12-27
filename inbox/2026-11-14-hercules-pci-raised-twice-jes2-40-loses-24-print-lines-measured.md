# Hercules raises the PCI of a write CCW twice; JES2 4.0 (MVS 3.7 starter system) then skips blocks of 24 print lines

Date: 2026-11-14. Source: project mvsce (mvslovers/mvsce issue #7,
`internals/print-loss.md`). Upstream: SDL-Hercules-390/hyperion#906 (issue
with reproduction), PR #907 (fix, branch `fix/pci-raised-twice` on
mvslovers/hyperion, commit 34c1bc40), **merged into develop on 2026-11-14
08:39 UTC as 7607b082**; #906 closed. **Reverted the same day by PR #909** after a false regression report from us (an unrelated, sporadic S40D in an arm64 image build, mvs-docker#48); re-application requested on #907.

## Measured

- **Symptom:** on the MVS 3.7 starter system (`HASP-II, VERSION JES2 4.0`),
  output printed to a 1403 (00E, `prt00e.txt`) misses whole blocks of
  **exactly 24 lines**, with no message. In the mvsce build it removed one
  step's `IEF142I` from Jay Moseley's USERMODS job log (158 of 159 steps).
- **Stress test** (S1 starter volumes, conf/smp1.cnf): job A = IEBGENER of
  20,000 numbered cards to SYSOUT=A, job B = 200 IEFBR14 steps with a temp
  data set each.
  - local Hercules 4.10.0.11800 (ga29f6c48), one instance: 2 of 25 A jobs lost lines;
  - four instances in parallel: 84 of 100 A jobs, 4 of 100 B jobs; 210 gaps, every one 24 lines;
  - Apple `container` (Linux arm64 VM), Hercules 4.7.0, 4.9.1 and a742398,
    1/2/4/8 CPUs: **every third group of 24 lost, deterministic**;
  - natively built a742398 and develop 5648e0e7, four in parallel: 0 of 100 A jobs complete;
  - same two without the second PCI raise: **100 of 100 A and B**.
- **Generated MVS 3.8j (JES2 4.1)**, same test via socket reader, 75 A + 75 B jobs,
  also two in parallel: **no loss**, unpatched Hercules.
- `&PRTBOPT=NO` in the starter's SYS1.PARMLIB(JES2PARM) reduced the loss
  (44 instead of 16 of 100 complete) but JES2 4.0 still used PCI (2,440
  PCI-flagged CCWs in one traced run).

## Mechanism (CCW trace `t+00e`)

JES2 4.0 prints in groups of 24 write CCWs (op 09, flags 60, data 24
bytes here), separated by NOPs (op 03), and extends the running chain on
PCI interrupts, freeing the group behind. At every gap the trace shows the
**same PCI CSW twice** (`csw 10, stat 0080, count 0000, ccw 4A0298`, same
CCW address), no PCI-flagged CCW in between; JES2 then starts the next
channel program one group too far. The skipped lines are never in any
CCW: not a printer-file problem.

## Cause in Hercules (channel.c, develop 5648e0e7)

- After `fetch_ccw`: `if (flags & CCW_FLAGS_PCI) raise_pci(...)` (~line 5041).
- Every WRITE and non-immediate CONTROL CCW enters the prefetch table with
  its flags; after the device handler ran, the loop "Determine prefetched
  CCW limit and raise requested PCI interrupts" raised the PCI again
  (~line 5657). Introduced by accb0fc0 ("Channel cleanup (Phase I)", 2013).
- `raise_pci` replaces a PCI not yet presented, so one or two interrupts
  depending on timing: explains the dependence on load and environment.
- Every fetched CCW incl. data-chained prefetch entries passes the
  fetch-time check (only TICs and CCWs failing at fetch do not), so the
  second raise is always a duplicate. Fix = drop it.

## Consequences

- Every Hercules without 34c1bc40 has it (released 4.x included; develop again since the revert #909).
  Long JES2 4.0 print output (sysgen jobs on the starter system) is most
  exposed.
- mvsce pins Hercules develop 7607b082.
- Not observed with JES2 4.1; why 4.1 is immune is not analysed.
