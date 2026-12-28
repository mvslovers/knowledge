---
id: ECO-0040
title: libc370 before 2.26.0 — __fabandon() after an fclose() that abended in CLOSE frees the stream's buffers a second time
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#705 (closed) and PR mvslovers/libc370#710 (merged 2026-10-22, 06b95fb): cause, dump reading and red/green table, throwaway MVS/CE containers, container-local job numbers"
  - "libc370 src/stdio/@@aclose.asm at v2.25.1 (FREEMAIN of ZBUFF1/ZBUFF2 before CLOSE, pointers not cleared); the file is unchanged from v2.10.3 to v2.25.1; the fix is in the diff to v2.26.0"
  - "libc370 test/mvs/tstfab705.c and jcl/tstf705.jcl; CHANGELOG 2.26.0 (#705); tag v2.26.0 contains 06b95fb"
verified_on: 2026-10-22
applies_to: [libc370, ftpd]
tags: [libc370, fclose, fabandon, aclose, freemain, double-free, a0a, sb14, close, recovery, subpool-0]
related: [MVS-SUP-0010]
---

## The claims

1. **`@@ACLOSE`, the CLOSE behind `fclose()`, FREEMAINs its block and record buffers
   (`ZBUFF1`, `ZBUFF2`, FREEMAIN RC, subpool 0) before it issues CLOSE, and before
   2.26.0 it left both pointers set.** `[source: libc370 v2.25.1]`
2. **When that CLOSE abends** (S B14-0C from the member STOW in `IGG0201Z`, no room in
   the PDS directory), the work area survives. A recovering caller that then calls
   `__fabandon()` runs `@@ACLOSE` a second time on it, and both buffers are freed
   again. Whatever subpool 0 storage was obtained in the holes in between is freed
   under its owner. `[tested]`
3. **On 2.10.3 the victim was `@@ACLOSE`'s own save area**, and the run ended in SA0A;
   `__fabandon()` caught it and returned `0x00A0A000`, on the first such abend in an
   address space only. `[tested]`
4. **On 2.25.1 `__fabandon()` returned 0 every time, but the defect was still there**:
   the second run frees the same addresses, it just hit no live storage in this
   probe. On the unfixed main branch a block claimed where a freed buffer had been was
   freed again. `[tested]`
5. **Fixed in 2.26.0.** The pointers are cleared before each FREEMAIN. The same
   release changes two more things in `__fabandon()`: it stores no PDS member from
   blocks already on DASD (before, it did, adding or replacing a member), and `-2`
   now means "the DD is still allocated" while a value above 0 means "CLOSE abended,
   the DD was freed". `[source: CHANGELOG 2.26.0]` `[tested]` (the probe, red and green)

## Evidence: two rounds per step

Consumer shape: `fopen("'PDS(NEWn)'","wb")`, 10 records, `fflush()`, `fclose()` under
`try()` → `IEC217I B14-0C,IGG0201Z`, then `__fabandon()`. The directory was filled
beforehand (20 entries, then STOW RC 12).

| Library | Round 1 `__fabandon()` | Round 2 | Runs |
|---|---|---|---|
| 2.10.3 | `0x00A0A000` (SA0A) | 0 | 6 of 6 steps |
| 2.10.3 + only `SDWAFREE` in `try()` (#640) | `0x00A0A000` | 0 | 3 of 3 (#640 is not the cause) |
| 2.25.1 (unfixed) | 0 | 0 | every run |

Dump of the 2.10.3 abend `[tested]` (inbox note of the run; PR #710
gives the PSW offset and the free-chain reading):

- `IEA700I A0A ... 00 00000060 00094B60`: FREEMAIN, subpool 0, length X'60' (the save
  area), at 094B60. The PSW is at `@@ACLOSE`+X'14E', behind the FREEMAIN of FUNEXIT.
- Before the second run: `zbuff1=00094260,324 zbuff2=00094B68,54`.
- The subpool 0 free chain held X'58' bytes at 094B68-094BC0, inside the save area
  094B60-094BC0: exactly `ZBUFF2`, freed a second time.

Red and green: the probe GETMAINs, between the two closes, exactly the storage a freed
buffer had. FREEMAIN RC of that block afterwards answers 0 only if nobody freed it.

| Library | Pointers after the abended CLOSE | Claimed block after `__fabandon()` |
|---|---|---|
| main before the fix | still set | FREEMAIN RC=4, freed a second time |
| main with the fix | `00000000,0` | RC=0 |
| 2.10.3 | still set | RC=4 |
| 2.10.3 + only the `@@ACLOSE` change | `00000000,0` | RC=0 |

## Rules

- An assembler routine that frees storage **before** a service that can abend, on a
  work area that a recovering caller may hand it again, clears its pointers before the
  FREEMAIN.
- FREEMAIN RC is no protection against a double free. It frees whatever lives at that
  address now; the abend (A0A) comes later, when the real owner frees it with
  FREEMAIN R.

## Not measured

- Why only the first occurrence per address space abended on 2.10.3: GETMAIN placement
  is the reading, where the second run's save area went in round 2 was not measured.
  `[inferred]`
- Why 2.25.1 shows no SA0A: a different storage layout after the many changes since
  2.10.3. `[inferred]`

What the abended CLOSE itself leaves behind (the DCB and the DD) is **MVS-SUP-0010**.
