# MVS 3.7/3.8: a tape is asked for in three ways; a second devinit of the same tape during OPEN abends 137-0C

Date: 2026-11-13. Source: project mvsce (stages S2-S4 of the automated Jay
Moseley sysgen, driver/mvsce/mvs.py), Hercules 4.10.0.11800, console logs
build/logs/s2.log, s4.log.

## Measured

- **IEF238D** `*nn IEF238D job - REPLY DEVICE NAME OR 'CANCEL'.`, preceded by
  `IEF244I ... UNABLE TO ALLOCATE`, `IEF247I ... 170,171 OFFLINE`: the drive
  is offline (first tape job after an IPL). Answer: devinit the tape, then
  `r nn,170`.
- **IEF233A** `*IEF233A M 170,J90012,,SMPJOB04,SMP` (no reply id): drive
  online, mount at allocation (SMPJOB04; MVS03 on the new system asks
  `IEF233A M 100,TSOAPS`). Answer: devinit only.
- **IEC501A** `*IEC501A M 170,PTFS20,SL,6250 BPI,` (no reply id): drive online,
  mount at OPEN (SMPJOB02; SMP4P44's second tape T74172).
- After IEF238D + reply, MVS still shows `IEF233A M 170,<volser>` for the
  tape just mounted. **A second `devinit 170` of the same file at that point
  ends the OPEN with `IEC022I 137-0C,IFG0552R,SMPJOB01,SMP,SMPPTFIN,170,MVS38J`
  and `IEF450I ... ABEND S137`.** Automation must track what is on the drive
  and skip the devinit when the requested tape is already there; the drive
  is empty again after `IEF234E K 170,...` or `IEC502E K 170,...`.
- An unanswered mount is repeated as `IGF991E MOUNT PENDING FOR DEVICE 170`
  after about 3.5 to 6 minutes: a usable signal that nobody mounted it.
