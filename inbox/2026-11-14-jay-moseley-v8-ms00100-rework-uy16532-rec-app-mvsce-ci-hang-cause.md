# Jay Moseley's sysgen V8: MS00100 is Rob Prins' 2023 rework; UY16532 stays REC APP; why MVS/CE CI runs hung 6 hours

Date: 2026-11-13. Source: project mvsce (internals/proposal.md), Jay's
`mvsInstallationResources.tar.gz` (V8, md5 129898e0f0881078448358553bc6b4c1,
"updated August 2025"), its `tape/usermods.het` (created 2025-206 by the
HDR1 label), SMP LIST of the generated system (mvsce build log smp-s3.txt).

## Measured

- **MS00100 on Jay's V8 usermod tape is `++USERMOD(MS00100) REWORK(20230906)`**,
  rework history "2023-09-06: ROB PRINS: ALLOW VOLSER (******) ... SYSTEM
  RESIDENCE VOLUME", identical header to Rob's download ms00100.zip. A V8
  sysgen applies it (REC APP). So the receive-once trap of mvslovers'
  MVS/CE request (MVS-sysgen/sysgen#65) does not arise on a V8 base.
- V8's ZP60038 is `REWORK(20190727)`, ZP60017 has no rework; Rob's
  November 2026 packages are `REWORK(20261106)` and `REWORK(20261108)`.
- **UY16532** is on V8's `ptfs.het` and is applied by `sysgen06.jcl` as a
  prerequisite of ZP60014: `UY16532 TYPE = PTF, STATUS = REC APP`, not ACC,
  the same state MVS/CE 3.0 has.
- Jay's SYSCPK page gives the md5 of `SYSCPK.tar.gz` (Feb 2026) with one
  digit too many (`5c3628517cac1df10b1a63d88ca3bb3f9`); the file's md5 is
  `5c3628517cac1df10b1a63d88ca3bb3f`.
- **MVS-sysgen/sysgen CI runs cancelled after 6 h** (5 of the 12 runs up to
  2026-10-19): in run of PR #64 (2026-10-19) step 8 asked the rolling RAKF
  `latest` release for `rakf-tools.xmit`, the release had only
  `install_rakf.jcl`, sysgen.py raised, and the `until ./sysgen.py
  --CONTINUE` loop restarted it 1,835 times until GitHub cancelled the job.
  The other four were not examined.
