# 2026-10-22 — libc370 @@ACLOSE freed its buffers twice after a CLOSE that abended (SB14), SA0A in __fabandon()

Source: libc370 #705 (consumer: mvslovers/ftpd#232, FTP STOR into a PDS with a full directory).
Platform: MVS 3.8j, MVS/CE in throwaway local containers (`mvsce-target up`, Apple `container`), all
taken down afterwards. Probe: libc370 `test/mvs/tstfab705.c` + `jcl/tstf705.jcl` (branch
fix/fabandon-705). Approved for the KB by the maintainer, 2026-10-22.

## Finding

`@@ACLOSE` (libc370 `src/stdio/@@aclose.asm`, the CLOSE behind `fclose()`) FREEMAINs its block and
record buffers (`ZBUFF1`, `ZBUFF2` in the work area, FREEMAIN RC, SP 0) **before** it issues CLOSE,
and did not clear the two pointers. When the CLOSE then abends — SB14-0C from IGG0201Z's member STOW
when the PDS directory has no room — the work area survives with stale pointers. A recovering caller
that then calls `__fabandon()` runs `@@ACLOSE` a second time on the same work area, and that second
run FREEMAINs both buffers **again**. Whatever SP 0 storage was obtained in the holes in between is
freed under its owner.

On libc370 2.10.3 the victim was `@@ACLOSE`'s own save area: the second run's FUNHEAD GETMAINs a
X'60' save area, it lands over the freed ZBUFF2 hole, the repeated FREEMAIN RC of ZBUFF2 frees most of
it, and FUNEXIT's FREEMAIN R of the save area abends **A0A**. `__fabandon()` catches that under its
own `try()` and returned `0x00A0A000`.

## Measured

Consumer shape: `fopen("'PDS(NEWn)'","wb")`, 10 records, `fflush()`, `fclose()` under `try()` →
`IEC217I B14-0C,IGG0201Z`, then `__fabandon()`. The directory is filled beforehand with STOW 'A'
(20 entries, then STOW rc 12), so the SB14 is the first one in the address space. Two rounds per
step.

| Library | Round 1 `__fabandon()` | Round 2 | Runs |
|---|---|---|---|
| 2.10.3 | `0x00A0A000` (SA0A) | 0 | 6 of 6 steps (containers libc370-19688, -22356, -25395, -25840; JOB00019 each) |
| 2.10.3 + only `SDWAFREE` in try() (#640) | `0x00A0A000` | 0 | 3 of 3 (libc370-22356, JOB00019) — #640 is not the cause |
| 2.25.1 (main, unfixed) | 0 | 0 | every run — the double free still happens, it just hits no live storage there |

**Dump** (2.10.3, step BARER of JOB00019 in libc370-25840, and step AR of JOB00019 in libc370-24945;
the probe's mode A repeats the second `@@ACLOSE` without an ESTAE so the abend leaves a SYSUDUMP):

- `IEA700I A0A-  1 TSTF705 BARER 00 00000060 00094B60 00000058` — FREEMAIN SP 0, length X'60', address
  094B60.
- `PSW AT ENTRY TO ABEND 078D3000 00098486 ILC 2 INTC 000A`; `@@ACLOSE` entry 00098338 (probe WTO), so
  offset X'14E'. In the as370 listing of `@@aclose.asm`, X'14C' is the `SVC 10` of FUNEXIT that frees
  the save area (`DC AL3(WORKLEN)` = X'60'). SVRB registers: R0 = 00000060, R1 = 00094B60,
  R10 = 000945F8 (the work area), R13 = 00094B60.
- Probe WTO before the second run: `zbuff1=00094260,324 zbuff2=00094B68,54` — the pointers survive
  the abended CLOSE.
- SP 0 free chain in the dump (DQE BLK 00094000): free X'58' bytes ending at 094BC0, i.e. 094B68–094BC0,
  inside the save area 094B60–094BC0 — exactly ZBUFF2 (X'54' rounded to X'58'). The work area
  (0945F8) had been freed too: the FREEMAIN R of the work area before FUNEXIT succeeded.

**SB14 processing had already closed the DCB.** DCB dump after the abended `fclose()`: OFLGS (+X'30')
= X'02' (not open), the DDNAME is back at +X'28' (`E2E8E2F0F0F0F0F3` = SYS00003), DCBBUFCA's low bit is
on. So the second CLOSE is a no-op, FREEPOOL is skipped, and the unallocation of the DD that
`__fabandon()` does next succeeds: the DD was gone from the DSAB chain after every round, on every
library, also after the `0x00A0A000` return, and `remove()` (IDCAMS DELETE) of the PDS from the same
address space answered 0. libc370 had documented ">0 = CLOSE abended, the DD is still held"; that was
never measured and is wrong for this shape.

**Red/green of the fix** (clear ZBUFF1/ZBUFF2 before each FREEMAIN). The probe claims, with its own
GETMAIN RC SP 0 of the exact rounded length, the storage where each freed buffer was; a block that lands
exactly there must still be its own after `__fabandon()` (FREEMAIN RC of it answers 0):

| Library | Pointers after the abended CLOSE | Claimed block after `__fabandon()` |
|---|---|---|
| main before the fix | still set (`zbuff1=000B1240,324 zbuff2=000B11E8,54`) | FREEMAIN rc=4 — freed a second time |
| main with the fix | `00000000,0` | FREEMAIN rc=0 |
| 2.10.3 | still set | rc=4 |
| 2.10.3 + only the `@@ACLOSE` change | `00000000,0` | rc=0 |

Containers libc370-33272 (JOB00035) and libc370-43699 (JOB00035), the same result in both.

Also measured in the same runs: `__fabandon()` on a member with room in the directory and two blocks on
DASD stored the member (a new member appeared; an existing one was replaced by the new blocks) because
its CLOSE STOWs; libc370 now sets DCBCNSTO in `__adisc()` (same mechanism as #524).

## Inferred, not measured

- Why only the **first** occurrence per address space abended: GETMAIN placement. In round 1 the
  second run's save area landed on the freed ZBUFF2 hole; in round 2 (ZBUFF2 again at 094B68) it did
  not. Where it went in round 2 was not measured.
- Why main (2.25.1) shows no A0A: a different storage layout from the many changes since 2.10.3
  (`@@aclose.asm` itself is unchanged), so the double free hit free storage. It is the same defect
  and can free a live block whenever something GETMAINs SP 0 in between, which a server's recovery
  routine plausibly does.

## Rules that follow

- An assembler routine that frees storage before a service that can abend, on a work area a caller
  may hand it again after recovery, must clear its pointers before the FREEMAIN.
- A recovered abend inside CLOSE does not by itself mean the DCB is still open or the DD held: read
  the DCB (OFLGS, DDNAME) or the unallocation result instead of inferring it from the abend.
- FREEMAIN RC does not protect against a double free: it frees whatever lives there now; only the
  later FREEMAIN R by the real owner abends (A0A).
