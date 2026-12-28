# Ingest log

One line per ingest run (`CLAUDE.md` §8). This is what makes the KB checkable
rather than merely believable.

| date | source | created | changed | conflicts |
|---|---|---|---|---|
| 2026-10-22 | weekly inbox ingest — 23 of 24 inbox files (21 fully, 2 in part; Hercules X'75' measurements, libc370 runtime notes, SCRATCH/VSAM, RAKF/JESSPOOL, SMP 4 notes, the 106-0F fetch fault) re-checked against public issues/PRs, release tags, and the RAKF, libc370, hyperion, ftpd, mvsMF and mbt sources; throwaway-container job numbers are container-local | `MVS-TCP-0001`–`0008`, `ECO-0010`–`0014`, `ECO-0020`–`0022`, `MVS-SUP-0001`–`0002`, `MVS-JCL-0002`, `MVS-LNK-0002`–`0005`, `MVS-DASD-0002`, `MVS-VSAM-0001`–`0003`, `MVS-SEC-0001`–`0012`, `MVS-JES2-0001`–`0002`, `MVS-SMP-0006`–`0014` | `ECO-0007` (marked correction: the UCLIN-upgrade text is superseded by `DELETE`), `ECO-0008` (marked addition: statements qualified by RAKF build), `MVS-SMP-0005` (marked addendum), `MVS-LNK-0001` (106-0F is a third cause), `ECO-0001`, `ECO-0003`, `ECO-0006`, `MVS-DASD-0001`, `MVS-SMP-0001`/`0002`/`0004` (`related:` only); `CLAUDE.md` §3 layout gains `mvs/security/` | none |
| 2026-10-18 | inbox `2026-09-25-ihbinnra-bpam-reader.md` — rexx370's BPAM exec reader (rexx370#230, PR #232), JOB01197 on MVS/CE LAB; every claim re-derived from the artefacts: `FIND.asm`, `IHBINNRA.asm`, `ieziob.asm`, libc370 `@@aread.asm`, rexx370 `asm/irxbpam.asm` | `MVS-FIND-0001`, `MVS-BSAM-0001`, `MVS-BSAM-0002`, `MVS-OPEN-0001` | `MVS-BLDL-0001` (pointer to `MVS-FIND-0001`), `MVS-JCL-0001` (`related:` → `MVS-BSAM-0001`) | none |
| 2026-10-18 | oftpd session — TSTPROT and TSTSVC in a throwaway MVS/CE container (oftpd#15 closed, #16 measured; oftpd `internals/xmem.md` section 12) | none | `MVS-PROT-0001` (**measured**: key-8 access to subpool 241 answers CC 1, fetch yes / store no, against a key-8 heap control at CC 0; the granularity stays open and a passive scan cannot close it; `verified_on` 2026-10-18, MVS/CE; status stays `inferred` because the MVCK claim itself is still unmeasured) | none |
| 2026-10-18 | oftpd session — Hercules (hyperion) `control.c`, the `E501 test_protection` handler, read while writing the oftpd#15 probe | none | `MVS-PROT-0001` (**TPROT is privileged** — `PRIV_CHECK`; the key comes from `effective_addr2 & 0xF0`, not from the PSW; the CC order now has a source; the consequence that an unauthorized caller can never check its own access) | none |
| 2026-10-18 | oftpd session — an ecosystem-wide as370 return-code census: clean clones of 13 projects' HEADs built with a logging shim as `MBT_AS` and first on `PATH`, plus a column-72 positive control (as370 1.6.3 802dde1, mbt 3.0.0-dev 436396f) | none | `ECO-0009` (what an rc-4 deck loses, measured: 4 bytes of text against 2; the 818/0 census; the `.s`-vs-`.asm` scope line; the CRLF miscount; `verified_on` → 2026-10-18; filed as mvslovers/mbt#286, the gating decision stays **open**) | none |
| 2026-10-18 | oftpd session — inbox `2026-10-17-oftpsvc-review-vier-beobachtungen.md` (review of `oftpd/asm/oftpsvc.asm`): as370 1.6.3 host runs, IBM `IHAACEE.asm` read by the libc370 session, mbt `internal/build/build.go` | `MVS-PROT-0001`, `ECO-0009` | `ECO-0008` (`ACEEUSER` is length-prefixed; libc370 2.18.0 carries the subfields), `ECO-0004` (`related:` link only -- its `IEAVSY50` item is **held back pending a measurement**, see below) | none |
| 2026-10-18 | oftpd session — the SVC 237 install/restore run on m38x (MVSCE-EXP): `GET /cgi-bin/tasks/syslog` at `mvsdev.lan:8383`, `mbt target console m38x`, oftpd `internals/xmem.md` section 10 | none | `MVS-HERC-0001` (the HTML `tasks/syslog` route; `msgcount` counts messages and the reader's own `D` commands fill the window — answers part of its open "Not measured" bullet; `D A,<jobname>` invalid; the m38x port pair; `verified_on` → 2026-10-18, `applies_to` + `oftpd`) | none |
| 2026-09-26 | rexx370 session — BREXX/370 coexistence on MVSCE-LAB (JOB01315/01316, fix PR #244, JOB01319/01324/01333, foreground run); brexx370 source 794b701 (rxinit.hlasm, rxterm.hlasm, #ENVCTX) | `MVS-TSO-0003` | `MVS-TSO-0001`, `MVS-TSO-0002` (`related:` → `MVS-TSO-0003`) | none |
| 2026-09-25 | rexx370 session — ZMG0002 reinstall on MVSCE-LAB: RESTORE CHECK/RESTORE JOB01301/01302, AMBLIST JOB01303/01304, REJECT JOB01305/01306, LIST JOB01307, RECEIVE/APPLY/verify JOB01310–01313 | `MVS-SMP-0005` | `ECO-0007`, `MVS-SMP-0004` (`related:` → `MVS-SMP-0005`) | none |
| 2026-09-25 | rexx370 session — USERMOD ZMG0002 on MVSCE-LAB: RECEIVE JOB01259, APPLY CHECK JOB01260, APPLY JOB01261 (LKDPRINT), verify JOB01262 | none | `MVS-SMP-0004` (open question on ++JCLIN-added modules answered, `[tested]`) | none |
| 2026-09-25 | rexx370 session — MVSCE-LAB TSO repair: APPLY UY43678/UZ42826 JOB01231 (LKDPRINT), AMBLIST JOB01232, ACCEPT UY43678/UZ42826/UY16532 JOB01234, AMBLIST AOST4 JOB01235; CDS LMOD entries JOB01219/JOB01226 | `MVS-SMP-0004` | `ECO-0007`, `MVS-SMP-0001`, `MVS-SMP-0002`, `MVS-SMP-0003` (`related:` → `MVS-SMP-0004`) | none |
| 2026-09-25 | MVS/CE LAB JOB01201 (KBBLDL: six BLDL forms, IFOX00 listing); SYS1.LINKLIB / SYS1.LPALIB member lists; `IGC018` `CLRENT` / `LIB` | none | `MVS-BLDL-0001` (→ `tested`; root cause narrowed to `(1)`; DCB=0 search order corrected; LPA not searched; R/Z byte reading; control probe rewritten), `CF-2026-002` + `CF-2026-003` (closed, outcome B); `tools/kb-lint.py` (CF warning only for open conflicts) | `CF-2026-002`, `CF-2026-003` closed |
| 2026-09-25 | KB consistency pass — `tools/kb-index.py`, `tools/kb-lint.py`, `IHBINNRA` / `BLDL` macro source, `IGC018` (SVC 18) | `CF-2026-002`, `CF-2026-003`; `tools/kb-lint.py` | `MVS-BLDL-0001` (→ `disputed`; `applies_to` free-text entry dropped), `ECO-0001` (→ `disputed`; `related:` reciprocates `ECO-0008`), `ECO-0007` (`related:` reciprocates `ECO-0008`); `CLAUDE.md` §3 layout gains `mvs/jcl/` | `CF-2026-002`, `CF-2026-003` |
| 2026-09-24 | rexx370 session — WP-33-TSO on MVSCE-LAB (JOB01181, JOB01185, JOB01189, JOB01192, s3270 foreground run); IKT0009C, IKJEFT01 sources | `MVS-TSO-0001`, `MVS-TSO-0002`, `PM-2026-004` | none | none |
| 2026-09-23 | *(backfilled 2026-09-25 from front matter)* rexx370 session — IKJEFTRX BLDL on MVSCE-LAB (JOB01125/01127/01129/01131); IKJEBECI, IKJEBESA sources | `MVS-BLDL-0001` | `PM-2026-001` (`related:` → `MVS-BLDL-0001`) | none |
| 2026-09-23 | MVSHIST session — SMP 4 experiments on MVSCE-LAB (jobs JOB01077–JOB01095) and TK3/TK5 zone measurements | `MVS-SMP-0001`, `MVS-SMP-0002`, `MVS-SMP-0003` | `ECO-0007` (open question on requisite zones answered; RC-04 note qualified; `related:` extended) | none |
| 2026-08-04 | *(backfilled 2026-09-25 from front matter and file dates)* httpd, libc370, ufsd, nsf370, cc370, rexx370 repositories | `ECO-0006`, `MVS-ENC-0001`, `MVS-SSI-0001`, `PM-2026-001`, `PM-2026-002`, `UFSD-ADR-0001`; `tools/kb-index.py` | `ECO-0002`, `ECO-0003`, `ECO-0004` (`related:` links) | none |

## 2026-10-22 — weekly inbox ingest

23 of the 24 inbox files were ingested: 21 fully (deleted) and 2 only in part (their remainders stay
in the inbox). `2026-10-17-eco0004-ieavsy50-pending-measurement.md` was not touched. Every claim was checked against the issue, PR, release or
source it cites, not against the inbox text. The IBM listings (`IEAVSY50`, `IGG0290A`, `IGG0CLAL`,
`IGG0CLB6`, `IHASDWA`) were not reachable, so mechanisms that rest on them are tagged `inferred`
("from the inbox note; the listing was not re-read at ingest") and the measurements stay `tested`.
Job outputs of the throwaway containers are gone; the quoted output in the item plus the public
issue/PR carry them.

**Corrections to the inbox text** (the documents state the fact; the item was outdated or wrong):

- "Unreleased on 2026-10-20" for libc370 PR #679 and #683: both shipped in libc370 v2.24.0
  (2026-10-20); the `try()` fix is in 2.23.0 and the lazy file-table fix in 2.24.1.
- hyperion#161 is still open (reopened after probe PR #656), not closed; upstream PRs #885 and
  #895 are merged. "25 of 30 rounds" in the `gethostbyname` run includes 5 control rounds.
- The SYSENV lazy start is libc370 2.16.0, not 2.15.0 (v2.24.1 release notes).
- "CE has RAKF 2.0.0": the image prints `RAKF V2R0M0` but is an older build than the release;
  `ECO-0008`'s "1.2.6 deployed, including MVS/CE" is wrong for MVS/CE. FTPD "1.3.0" does not exist;
  the measurements are cited to main at `d9c88fa`. mvsMF also has a token cookie login (v1.3.0).
- "An id this system never saw reports nothing to do" (smp.md and the SMP item) is wrong: it
  reports HMA2532 + HMA2560 and ends RC 08 (`MVS-SMP-0009`). smp.md should be corrected.
- The 7 vs 8 `106-F` lines, a JOB37 reference that is in no public comment, and the cited
  httpd#303 (the MIME issue; the socket measurement is PR #306).

**Left out, with the claim and the reason:**

- Hercules X'75': the IEFACTRT field order (the item itself says unchecked); the cause of the heap
  abort and of the external 636-byte report (never investigated); `gethostbyaddr` as a measured stall
  (the control returned NULL, so `[source]` only).
- libc370: what a LINKed module that ends with its own `estae()` leaves behind (unmeasured); SVC 99
  `&&Name` error 1708 and `fclose(stdin)`/`freopen()` ending S A0A (no source, no output) — both stay
  in the inbox; whether the time zone shows the same lazy-init pattern (never tested).
- RAKF: the cold-start mechanism is `[inferred]` (the two garbage-table cases cannot isolate
  "profiles only missing"); mvsMF hold/release never run; FTPD main's immediate `530` is source only.
- SMP: the APF dsname+volser paragraph (volser pairing not publicly evidenced, orphan hazard an
  unmeasured inference) stays in the inbox; the "every project declares `prereq = []`" claim and the
  FMID registry parts are not KB material and not verifiable from the `project.toml` files.
- `ECO-0004` item: untouched; it asks for an MVS measurement first and rests on `IEAVSY50`.

**Open points noticed, not changed:** `ECO-0003`'s caveat that `__start` re-opens the standard
streams may be stale since the lazy streams of 2.15.0; `ECO-0008`'s "requested group wins" (TK5)
was not reproduced on RAKF 2.0.0 and the source does not explain it; `ECO-0007`'s and the
SMP documents' `verified_platforms` / sources lines still name private stands (older text, not
touched).

**Documents:**

- `MVS-TCP-0001` (`source`): the Hercules X'75' interface — two instructions per call, slot tables, 256-byte segments.
- `MVS-TCP-0002`: `select()` can miss a readable socket because the emulator takes `nfds` from the highest socket's host descriptor.
- `MVS-TCP-0003`: `gethostbyname()` stops the emulated CPU for as long as the host resolver takes (5 s measured).
- `MVS-TCP-0004`: GETERRORS returns the previous holder's error and GETERROR is shared by all address spaces; libc370 guard since 2.24.1.
- `MVS-TCP-0005`: above 256 bytes a restarted SEND or RECV corrupts data without hyperion#885; libc370 caps both at 256.
- `MVS-TCP-0006`: a partial RECV consumes what it returned (negative result, loopback only).
- `MVS-TCP-0007`: about 467 leaked X'75' conversations abort the Hercules process before the slot table fills.
- `MVS-TCP-0008`: the SELECT `aux2` is unchecked; a hand-built 2048 ends Hercules with SIGSEGV.
- `ECO-0010`: libc370 2.20.0 closes a program's sockets at program end, so a cancelled server frees its port (measured against 2.12.1).
- `ECO-0011`: `rename()` before 2.18.1 cut the new name at column 72; fixed in 2.18.1.
- `ECO-0012`: `try()` before 2.23.0 left the SDWA allocated, about 520 bytes per recovered abend.
- `MVS-SUP-0001`: an ESTAE retry exit must set SDWAFREE, or the SDWA stays allocated (mechanism `inferred`).
- `ECO-0013`: libc370 2.15.0–2.24.0 abended S0C4 in key 8 after the first `fopen()` ran in a key-0 window; fixed in 2.24.1.
- `MVS-SUP-0002`: storage obtained under PSW key 0 is key-0 storage, so key 8 gets S0C4 on a store.
- `ECO-0014`: testing a stdio read-error guard with a temporary data set and a second DD with a different DCB.
- `MVS-JCL-0002`: a JCL DD stays allocated after libc370's SVC 99 unallocation; the return code was not measured.
- `MVS-DASD-0002`: SCRATCH ignores the expiration date for years after 1999.
- `MVS-VSAM-0001`: SHOWCB FDBK returns only the reason code.
- `MVS-VSAM-0002`: under RAKF a normal job's DEFINE makes catalogs RACF-indicated (ADSP) and VSAM then skips cluster passwords.
- `MVS-VSAM-0003`: the SHOWCB MF=G parameter list is 8n+20 bytes.
- `MVS-LNK-0002`–`0005`: the sporadic 106-0F fetch fault (plus the 4.9.1 wrong module image), the permanent storage leak after a failed fetch, the ERRET register convention for LOAD vs LINK, and a LOAD-held copy surviving.
- `MVS-SEC-0001`/`0002`: UADS OPER and RAKF column 28 are independent operator flags; the UADS member layout and attribute byte.
- `MVS-SEC-0003`: TSO STATUS, OUTPUT and CANCEL check the job-name prefix.
- `MVS-SEC-0004`–`0008`: JESSPOOL return codes and precedence; the 8-character entity cap; last matching profile in EBCDIC order wins; the operations bypass applies only to DATASET, DASDVOL and TAPEVOL; group/access pair profiles and the mandatory universal line.
- `MVS-SEC-0009`–`0012`: the profile loader sorts its input and abends only on bad records; RAKF 2.0.0 against the older RAKF in the MVS/CE image; a 2.0.0 install needs a CLPA IPL and valid tables; the started-task user and group come from the USERS table.
- `MVS-JES2-0001`/`0002`: no JES2 node name on 3.8j; the JESJOB owner is empty for reader jobs without USER and SYSTEM for started tasks.
- `ECO-0020`–`0022`: the libc370 `racf_auth`/`racf_login` contract; FTPD JES mode and mvsMF restjobs, where the owner is a display filter and login is gated by FACILITY FTPAUTH.
- `MVS-SMP-0006`–`0014`: element ownership (`NOT SEL`); a return code is no proof of an install and `^` is mangled on the mvsMF job-submit path; `++VER DELETE`; DELBY tombstones and `UCLIN DEL SYSMOD`; DELETE resolves the ddname in its own job (HMA2832); aliases need `TALIAS`; `REQ` is conjunctive; RESTORE and REJECT after ACCEPT; removing a product with a dummy DELETE function.

## 2026-10-18 — the BPAM reader's three observations, and the one that was already in

The inbox item sat untracked since 2026-09-25 and was never committed, so it
existed on one machine only. Three observations, and they did not all survive
contact with the KB in the shape they were written.

**Observation 1 claimed to precise `MVS-BLDL-0001`** — that its rule
"register notation does not work" was too broad. It is not: that correction
had already landed the *same day* the note was written, through `CF-2026-002`
and JOB01201, and the document has said "only `(1)` fails" ever since. Taking
the note at its word would have produced a correction to a sentence that no
longer exists. **The claim beside a measurement is the part that goes stale,
and reading the note is not reading the document.**

What *was* new in it is the generalisation: `IHBINNRA` is the inner macro of
`FIND` as well as `BLDL`, so `FIND …,D` carries the identical trap, and
`MVS-BLDL-0001` could not say so because it was measured on `BLDL` alone.
That is now **`MVS-FIND-0001`**, `status: source` — the expansion is read in
`FIND.asm` and `IHBINNRA.asm`, but no job has yet run `FIND …,(1),D` and
watched it fail.

Reading the macro also narrowed the rule the note states. The note says
"registers 0 and 1 are dangerous for either operand"; the expansion says the
single dangerous case is **the second operand in R1**. `(0)` as the second
operand is safe because `.CHKB` exits on it and leaves a preloaded R0 alone,
and R0 as the *first* operand is safe because it is copied into R1 before
anything else happens. The conservative habit stays right for code; the fact
is narrower, and the document carries both with the difference named.

**Observations 2 and 3 were new and are now `tested`**, both from JOB01197:

- **`MVS-BSAM-0001`** — a short block's length is `DCBBLKSI` minus the CSW
  residual count, the halfword at `IOB+14`, with the IOB reached through
  `DECB+16`. The note's offsets check out against `ieziob.asm`: `IOBCSW` is
  `0CL7` at +9, so `IOBCSW+5` really is +14. libc370's `@@AREAD` does exactly
  this, which is where the pattern came from.
- **`MVS-BSAM-0002`** — `EODAD` and `SYNAD` are entered from `CHECK` with
  R2–R13 untouched, and only `SYNAD` returns; `EODAD` branches into the
  caller's own code and never comes back to the instruction after the
  `CHECK`.
- **`MVS-OPEN-0001`** — split out of observation 3, which covered two topics.
  `OPEN` on a missing DD writes `IEC130I` and returns with `DCBOFOPN` off
  rather than abending, so the bit is the only reliable test.

No conflicts. Nothing in the KB contradicted the new material; the one
apparent contradiction was the note being three weeks behind the document it
meant to correct. `inbox/` is down to the one `2026-10-17` item, which is
held back pending a measurement.

## 2026-10-18 — the CSA question is measured, and the scan that nearly answered it wrongly

`MVS-PROT-0001` rested on a premise it could not check: that key-0 CSA is not
fetch-protected, so a key-8 program may read it. Measured now on MVS/CE in a
throwaway container, with `TPROT` asking about key 8 from an authorized
program: subpool 241 and a `__loadhi` module area both answer **CC 1** —
fetch permitted, store refused — against an ordinary key-8 heap control at
CC 0. The control is load-bearing: without it CC 1 would be a number with no
scale.

So the premise holds, and with it the document's opening claim: an
unauthorized caller really can read key-0 CSA, so moving data under the
caller's key really does not keep a forged pointer out of it.

**The status stays `inferred` even so.** What was measured is the premise;
the headline statement about `MVCK`'s key operand is still an architecture
claim nobody here has run. Marking the document `tested` would transfer the
confidence of the measurement onto the sentence it supports, which is the
move §6 exists to prevent. The body now carries a status per claim instead.

**And the granularity scan in the same job produced a false finding first.**
Its grid started at an arbitrary `getmain()` address, so every probe sat at
that address modulo 2048; the test for a boundary at an odd 2 K could not be
true for any input, and it duly reported "no 2K-only boundary seen" while the
assertion above it passed. Aligned, the transitions are clean — and the
conclusion is now *NOT SETTLED* rather than "4 K", because MVS allocates in
pages and therefore never produces that boundary either way. An absence is
not evidence here; only a positive would have been.

Both of those are the same shape the root `CLAUDE.md` names, and this time it
reached a measurement: the number was real, the sentence beside it was not,
and nothing in the run would have flagged it.

## 2026-10-18 — TPROT is privileged, which is a design fact and not a test detail

Found while writing the oftpd#15 probe, by reading the emulator rather than
reasoning: Hercules' `E501` handler calls `PRIV_CHECK(regs)` right after the
operand decode, so a problem-state program issuing `TPROT` gets S0C2.

`MVS-PROT-0001` recommended `TPROT` as the store check without saying who may
issue one. Three things follow, now in the entry:

- The key being tested comes from bits 24-27 of the **second operand's
  address**, not from the PSW key, and nothing is fetched from that address.
  So an authorized routine can ask about key 8 without being in key 8 — which
  is what makes the check usable at all.
- **An unauthorized caller can never check its own access.** Every such check
  has to be made by the service on the caller's behalf. A design that expected
  a client to validate its own pointers before calling has no instrument for
  it. oftpd's `TPRNG` already works this way, so this confirms rather than
  changes it.
- A measurement of the question needs an **APF-authorized job**. The probe
  I had first described to the MBT session as needing no authority at all
  would have abended and measured nothing; corrected before it was scheduled.

The condition-code order in the entry also has a source now (the same handler)
rather than being second-hand along with the rest. The document stays
`inferred`: a reading of the emulator our systems run on is better than an
inference and still not a run on MVS, and it says so.

## 2026-10-18 — what an as370 rc 4 actually costs, measured across the ecosystem

`ECO-0009` already recorded that mbt lets rc 4 pass and that `IFO026` lives in
that band. What it could not say was what an rc-4 deck loses, or what closing
the gap would cost. Both are now measured, and the entry carries them.

**The loss is an instruction, and the deck looks fine.** Two files of the same
four statements, differing only in a trailing comment reaching column 72:
`clean.o` has 4 bytes of text, `warn.o` has 2. The `BR 14` is simply absent.
That reproduces the shape of the httprexx `BALR`/`S0C1` case without waiting
for it to recur, which is what moves the entry from a worked example to a
property.

**Closing the gap would cost nothing today**: 818 as370 invocations across 13
projects, none with a non-zero return code. The number is only worth something
because of two controls. A column-72 file through the same shim logged rc 4 —
without it, "zero" would be the exit-0-and-plausible answer the root
`CLAUDE.md` warns about. And interception was checked arithmetically: libc370's
build prints `737 .s + 29 .asm` and the shim logged exactly 766 calls, so
nothing bypassed it by an absolute path.

**One correction to my own first pass, and it is the useful part.** The static
column-72 scan first reported 474 suspicious lines. 320 of them were a `\r`
from CRLF files sitting at byte 72 of a 71-character line, and most of the rest
were brexx370's card sequence numbers in columns 73-80 behind a real
continuation marker. Byte position is not column position until the line
endings have been looked at, and the `awk 'length($0) >= 72'` defence the entry
recommends cannot tell the three apart. That is now in the document, because
the defence is the thing a reader will actually run.

**Correction, same day, before anything acted on it.** The paragraph above
originally ended "the gating decision stays open and belongs to the
maintainer". It does not: the MBT session pointed at **mvslovers/mbt#278**
(2026-10-17), where the maintainer's position is recorded — rc 4 is a warning,
as on MVS, and he is against failing the build on it. I read that issue myself
before accepting the correction; it carries the same IFO026/BALR/S0C1 case and
the same pipe trap as `ECO-0009`, so the two were written the same day in
ignorance of each other.

So `ECO-0009` had recorded a question as open when the answer existed, and I
had reported it to the maintainer that way — which invited him to decide
something he had already decided, without either of us seeing it was a
reversal. The entry now names #278 in its sources, says the question was
answered on 2026-10-17, and states that the census is **evidence against a
decided question, not grounds to treat it as unmade**. mbt#286 stays open as
that evidence and is cross-linked; no session touches `build.go`.

The general shape is the one the root `CLAUDE.md` names: the measurement was
sound and checked twice, and the sentence beside it — "this is open" — was
carried over from a document rather than from a source. It was caught by the
session that owns the repo, which is the division that keeps working.

## 2026-10-18 — the SVC review's four observations, and one near-conflict

The inbox item was split four ways. Three were ingested; the fourth is held
back and stays in the inbox under a name of its own.

Created: **`MVS-PROT-0001`** — `MVCK`'s key operand is a fetch check, so moving
caller data under the caller's key does not keep a forged pointer out of key-0
storage; `TPROT` is the store check. Filed `inferred`, not `manual`: the
Principles of Operation is not held locally and is not in `sources/`, so the
condition-code table is second-hand and says so. Only the as370 encoding is
`tested`. oftpd#15 is the experiment that would make it `tested`, and it is
scheduled for its own reasons.

Created: **`ECO-0009`** — as370 exits with its severity, mbt gates at rc >= 8,
and the gap is rc 4, where `IFO026` (column-72 continuation) lives. Whether
rc 4 should fail a build is an open maintainer decision and is recorded as
such, not decided here.

**Not changed: `ECO-0004`, deliberately, and this is the interesting part of
the run.** Its sentence "Only R13 is preserved across the call" is `source`
from `@@xmpost.c` — the *caller* — while IBM's `IEAVSY50` exit notes say
"REGS 9,14 ARE SAVED". The three `IEAVSY50` readings were written into the
document during this ingest and then **taken back out the same day** at the
libc370 session's request: what it had was IBM's comment block and a code
reading, not a measurement, and it is building an authorized probe that loads
markers into R0-R15, issues the branch-entry XMPOST and reports which
registers come back. Until that runs, `ECO-0004` keeps its wording and the
item waits in `inbox/2026-10-17-eco0004-ieavsy50-pending-measurement.md`.

The only trace left in the document is the reciprocal `related:` link to
`MVS-PROT-0001`, which asserts nothing. Worth recording as the rule it
illustrates: a `source` claim from the callee does outrank one from the
caller (§9), but "outranks" decides a conflict — it does not license
upgrading a code reading into the document before anyone has run it (§0.4).

Changed: **`ECO-0008`** — a section on `ACEEUSER` being length-prefixed in
IBM's own `IHAACEE`, with the flat eight-byte `MVC` as the failure it invites,
and the caveat that three *consumers* were read and no producer, so the blank
padding is inferred.

Division of labour, recorded because it is the §9 defence working as intended:
the libc370 session read `IEAVSY50` and `IHAACEE` and produced the line
numbers; this session wrote the prose and does the ingest; libc370 cross-reads
what was written — and on `ECO-0004` it stopped the ingest, which is the half
of cross-reading that usually does not happen. Neither party both measured and
published the sentence beside the measurement.

One number in `MVS-PROT-0001` was caught the same way before it shipped: the
inbox note's "two probes cover a range up to 2048 because it spans at most two
**4 K** blocks" carries an XA-era granularity. S/370 keys cover **2 K**, which
makes the stated reason wrong while leaving the 2048 bound safe. The document
now states the bound, both candidate granularities, and that the one that
matters is unmeasured.

The original inbox file is deleted and replaced by the `ECO-0004` remainder.
`inbox/2026-09-25-ihbinnra-bpam-reader.md` remains and is untouched.

## 2026-09-25 — BLDL conflicts settled on MVS/CE LAB

One batch job, JOB01201 (`KBBLDL`), assembled a probe with IFOX00, linked it
into `&&LOAD` and ran six steps, one BLDL form each. Evidence is the WTO
output (return code plus 12 raw bytes of each entry), quoted in both CF
documents together with the macro expansions from the listing.

- **`CF-2026-002` closed, B:** only `BLDL 0,(1)` fails. `(0)`, `(2)` and the
  symbolic form produce identical entries.
- **`CF-2026-003` closed, B:** DCB=0 found a module that existed only in
  `//STEPLIB` (Z=`02`); an explicit `CVTLINK` DCB did not.
- **New, not asked for:** `IKJEFT01` is in `SYS1.LPALIB` on MVS/CE, and BLDL
  does not search the LPA. So the control probe as written in
  `MVS-BLDL-0001` (IEFBR14 + IKJEFT01, checked by R15) returns RC=4 even for
  a correct list. Rewritten to check `IEFBR14`'s R byte.
- **A trap in my own probe:** the step condition codes claimed "both
  entries found" for lists where the second was not. SVC 18 zeroes the R
  byte of every entry before it searches (`IGC018` `CLRENT`), which defeated
  the "TTR still `FFFFFF`" test. The raw bytes caught it. The fact is
  recorded in `MVS-BLDL-0001`.

Convention used for a closed conflict: the CF document takes the status of
its evidence (`tested`), gets a *Resolution* section, and keeps its links.
`kb-lint.py` now warns only about documents linked to an *open* CF.

Outside the KB, not edited: `rexx370/src_ptf/TODO_IKJEFT01.md` (Offen,
item 3) and the comment on `IKJEFTRX.ASM:82` still give "link library only"
as the reason.

## 2026-09-25 — consistency pass

Ran `tools/kb-index.py` and an ad-hoc lint over the working tree (§11's
`kb-lint.py` does not exist yet).

- HEAD's `INDEX.md` listed six documents that had never been committed
  (`ECO-0006`, `MVS-ENC-0001`, `MVS-SSI-0001`, `PM-2026-001`, `PM-2026-002`,
  `UFSD-ADR-0001`), and said it was generated by `tools/kb-index.py`, which
  was not committed either. Both are committed now.
- `ECO-0008` → `ECO-0001` / `ECO-0007` was not reciprocated; fixed.
- `MVS-BLDL-0001` carried `any module doing a BLDL` in `applies_to`, which
  the index turned into a project. Dropped.
- **`CF-2026-002`**: `MVS-BLDL-0001` generalises a measurement of `BLDL 0,(1)`
  to all register notation. The `IHBINNRA` expansion shows why `(1)` in
  particular fails (`LA 1,0` then `LR 0,1`) and suggests other registers
  work. The document is `disputed` until one job settles it.

Second round, same day:

- **`CF-2026-003`**: `MVS-BLDL-0001` says BLDL with DCB=0 searches only the
  link library. That claim has no source and was never measured, and SVC 18
  says the opposite: `IGC018` at `NOLNKSVC` searches the current TCB's
  JOBLIB/STEPLIB (`TCBJLB`) and only then `CVTLINK`. The same claim is in
  `rexx370/src_ptf/TODO_IKJEFT01.md` (Offen, item 3), which is not in the KB.
- `ECO-0001` goes from `assumed` to `disputed`, because `CF-2026-001` rests on
  it (§9). The TK4- gap is still marked, now inline as `[assumed]`.
- `tools/kb-lint.py` implements §11. It was checked against a copy with five
  planted faults and caught all of them (exit 1). On this tree it reports
  0 errors.

The 2026-09-23 BLDL and 2026-08-04 rows above were backfilled in this pass.
Both are reconstructed from the documents' front matter and file dates, not
from the sessions that wrote them.

## 2026-09-24 — TPUT in the background TMP, PUTLINE without a CPPL

Source: rexx370 WP-33-TSO (#228, PR #229) on `MVSCE-LAB`: measurements of TPUT
and PUTLINE output in a batch `IKJEFT01` step and in an s3270 foreground
session, read against `IKT0009C` (SVC 93) and the original `IKJEFT01`.

Created:

- **`MVS-TSO-0001`** — TPUT does nothing in the background TMP. SVC 93 returns
  without work, and without setting R15, when ASCBTSB is zero.
- **`MVS-TSO-0002`** — calling PUTLINE without a CPPL: the UPT via LWA+24 →
  PSCB+52, the ECT via LWA+32, the PTPB bytes and the CVTPUTL call.
- **`PM-2026-004`** — the postmortem, including the wrong turns: a green test
  that checked RCs, a stale LINKLIB, libc370's SYSPRINT, the reconstructed
  source, a 3270 session collision.

No existing document touched the topic, so no conflicts. `mvs/tso-rexx/` is
new.

## 2026-09-23 — SMP 4 requisite zones, receive state, RMID semantics

Source: live SMP 4 runs on `MVSCE-LAB` (MVS/CE 3.0.0, SMP 4 level 04.48)
applying and accepting `UY13431`, plus zone measurements against TK5 Update 5
and TK3 build listings. Full working notes stay in the MVSHIST repo
(`docs/03-tk3-vermessen.md`, `docs/03-zielzone-dlib.md`).

Created:

- **`MVS-SMP-0001`** — `APPLY` resolves requisites against the CDS, `ACCEPT`
  against the ACDS. Closes the open question in `ECO-0007`.
- **`MVS-SMP-0002`** — a received SYSMOD is unknown to `LIST CDS`; the receive
  state lives in `SMPPTS`.
- **`MVS-SMP-0003`** — `status: myth`. `RMID` is not the SYSMOD that installed
  the element, and RMID numbers carry no ordering.

Changed: `ECO-0007`. Its open question is struck through and answered; its RC-04
statement is qualified rather than replaced, because it was correct as written
and only incomplete.

No conflicts raised. Nothing in `ECO-0007` contradicted the new measurements —
`MVS-SMP-0002` extends its RC-04 note, `MVS-SMP-0001` answers a question it had
left explicitly open.

Not ingested, deliberately: an unexplained `IEF722I - FAILED - INVALID PASSWORD
GIVEN` on three consecutive APPLY jobs (JOB01080, JOB01081, JOB01083) on a
system that has no `SYS1.PASSWORD`. Not reproducible afterwards under controlled
variation of job name, job description, SMPCNTL content and submission path. No
root cause, therefore no document — recorded here so the observation is not lost.

## 2026-11-02 — weekly inbox run: FTPD recovery, FTPD 1.3.0 upgrade, RAKF without tables, SRC/MAC collisions, LNKLST and SYSDA placement

Sources: five inbox items of 2026-10-21 to 2026-11-01, all measured in throwaway
containers (TK5 image of 2026-10-18, MVS/CE 3.0.0). Claims were checked against the
sources the items cite: RAKF `ICHSFR00` / `ICHSEC00` at 4093978 and 019acf4, libc370
and ftpd source at origin/main, ftpd `docs/installation.md` at 5afc39a, and the fix
commit for the silent PASS (ftpd#258, PR #259, e039c02).

Created:

- **`MVS-SEC-0013`** — old RAKF without valid tables lets every `racf_login` and
  `racf_auth` through as STC/STCGROUP; RAKF 2.0.0 does not start.
- **`MVS-SMP-0015`** — the install job of an upgrade fails quietly in three ways
  (return codes that mislead, allocation order, stale XMIT).
- **`MVS-SMP-0016`** — `++SRC` named like a `MOD` is assembled, `++MAC` named like a
  `MAC` is skipped.
- **`MVS-DASD-0003`** — `SYS1.PARMLIB` full on TK5, SD37 (D37-04) on the first new
  member.
- **`MVS-DASD-0004`** — where `UNIT=SYSDA` without `VOL=SER` lands; SMP4 has no DDDEFs.
- **`MVS-LNK-0006`** — LNKLST library: master catalog or volser, volume online at IPL.

Changed: `ECO-0020` (traced why an unauthorized `PASS` is silent in FTPD: 240 s
silence, 421 after 303 s, `FTPD071E` after three; the former "not established"
bullet replaced; the `racf_set_acee()` MODESET path recorded as source only),
`MVS-SEC-0011` (missing members behave like invalid ones), `MVS-SMP-0008` and
`MVS-SMP-0014` (a second product, FTPD 1.3.0), and the `related` lists of
`MVS-SEC-0009`, `MVS-SEC-0010`, `MVS-SMP-0002`, `MVS-SMP-0006`, `MVS-SMP-0007`,
`MVS-SMP-0011`, `MVS-LNK-0001`, `MVS-DASD-0001`, `PM-2026-003` and `ECO-0007`
(reciprocal links).

No conflicts raised; nothing contradicted an existing document. One reading was not
adopted: the FTPD 1.3.0 item glosses `D37-04` as "the directory of the PDS is full".
`PM-2026-003` and ftpd's installation guide read `SD37` as out of space, and a compress
does not add directory blocks; `MVS-DASD-0003` records the measured abend and both
cures and marks the cause `[assumed]`.

Dropped from the items, not recorded: the port number and the PASV remark of the FTPD
1.3.0 item (a port of a private test setup), and a BREXX/370 space estimate taken as a
measurement (kept only as "calculated, not measured").

Left in the inbox, unchanged: `2026-10-17-eco0004-ieavsy50-pending-measurement.md`
(reading of IBM source, measurement pending), `2026-10-19-smp4-messungen-…`
(volser/orphan claims not verifiable from the cited sources) and
`2026-10-20-libc370-215-lazy-grtfile-in-key0-window-s0c4.md` (two side claims without
public source or output).

## 2026-11-09 — weekly inbox run: ISPF split screen and VGET/VPUT, freed subpool 1, PTS REJECT indicator

Stacked on the open PR for the 2026-11-02 run (branch `ingest-1454-weekly`), so that no
ID is used twice. Five new inbox items of 2026-11-04 to 2026-11-06. The measured items
cite raw result files in `mvslovers/usermods` (branch `zmg0003/ispf-test`); each row was
read back from them. The SMP item was reproduced on two fresh TK5 containers (digest
`sha256:2e4210c4…c14c6`).

Created:

- **`MVS-TSO-0006`** — ISPF logical screens share one ECT; `ECTIOWA` is per screen,
  `ECTENVBK` is not; two live BREXX/370 dialogs lose input.
- **`MVS-TSO-0007`** — `VGET` after `VPUT` without `DISPLAY` fetches or not, RC 0
  either way (4 measured cases; the length pattern is marked `[assumed]`).
- **`MVS-SUP-0003`** — reading a freed 36,864-byte subpool 1 area abends S0C4-11.
- **`MVS-SMP-0017`** — the PTS SYSTEM `REJECT` indicator decides whether RESTORE deletes
  the SYSMOD from SMPPTS; `DEL SYS REJECT` syntax (reproduced 2026-11-09).

Changed: `MVS-SMP-0013` (the syntax for `REJECT` is established; `PURGE` still is not),
`MVS-SMP-0005` (pointer to `MVS-SMP-0017`), and the `related:` lists of `MVS-TSO-0003`
and `MVS-SUP-0002` (reciprocal links).

No conflicts raised. Existing documents were extended, none contradicted:
`MVS-TSO-0003` records the stale `ECTENVBK` after a normal exit, `MVS-TSO-0006` adds
the ISPF case and the attention case; `MVS-SMP-0013` said the syntax was not
established, `MVS-SMP-0017` supplies it for `REJECT`.

Dropped from the items, not recorded as fact: the cross-screen TCB-reuse claim and the
"PA1 gave READY at a CLIST READ" claim of the ISPF split-screen item, and the design
history of `IKJCT441`'s owner word in the subpool 1 item (neither is in a public source).
The manual quotation in the SMP item was not checked against the manual and appears in
`MVS-SMP-0017` only as reported.

Left in the inbox:

- `2026-11-06-smp4-pts-reject-indicator-restore-reapply-measured.md` — trimmed to the
  part not reproduced (ZMG0003 specifics, MVS/CE `HMA3022`, the SUP form, instrument
  errors; the raw output is in scratchpads and will not last).
- `2026-11-06-wally-ispf-dynamic-area-attributes-measured.md` — unchanged. The data
  stream decoding is the whole evidence, and its probe commit is not in the cited project
  (the other commit shows only the panel and the program that use the area attributes),
  so no claim could be checked against output.
- The three older files of the 2026-11-02 run, unchanged for the same reasons.

## 2026-11-16 — weekly inbox run: Wally ISPF Help key, PF keys per application, SELECT CMD cut

Stacked on the open PR for the 2026-11-09 run (branch `ingest-1860-weekly`, itself stacked
on `ingest-1454-weekly`), so that no ID is used twice. Two new inbox items of 2026-11-11
and 2026-11-12, both from the SDSF clone project. Their claims were run again in a
throwaway MVS/CE container with mbt's TSO test driver (Wally ISPF V2.2.000, user IBMUSER);
the documents state what was reproduced and what was not.

Created:

- **`MVS-TSO-0008`** — the Help key shows the `.HELP` panel and nothing more (ZSEL, ZCONT,
  ZUP, ZHTOP, ZHINDEX not evaluated); without `.HELP` it returns to the dialog with RC 0
  and `.PFKEY`.
- **`MVS-TSO-0009`** — `ZPFnn` is stored per application ID; `PFK()` in a panel returns the
  default keys only; `KEYS` in a command field not named ZCMD reaches the dialog.
- **`MVS-TSO-0010`** — `SELECT CMD(%name parm)` drops the last character of `parm`
  (four call forms measured).

No conflicts raised. Nothing existing was contradicted; the ISPF items `MVS-TSO-0006` and
`MVS-TSO-0007` cover other ISPF behaviour.

Not reproduced, so recorded as reported (`assumed`) or left out:

- The TK5 tutorial driver (`LBTUTOR`, `ISPTUTOR`) and its key behaviour: the MVS/CE image
  has no such member and no TK5 container was started. Kept in `MVS-TSO-0008` only as
  a report.
- SDSF's own behaviour (PF7 showing SDSF's help, Help-key detection by `VCOPY`): SDSF was
  not run.
- The "255 bytes" padding of `ZPFnn` by length: seen only through a cut record.
- The inbox claim that ZVERB is blank after PF3: one run gave `END`, two gave blanks;
  `MVS-TSO-0008` says it is not established.

Left in the inbox, unchanged:

- `2026-11-06-wally-ispf-dynamic-area-attributes-measured.md` — the 3270 data stream decoding
  is the whole evidence and its probe commit is not in the cited project; nothing could
  be checked against output.
- `2026-11-06-smp4-pts-reject-indicator-restore-reapply-measured.md` — the trimmed remainder
  (see the 2026-11-09 entry).
- `2026-10-17-eco0004-ieavsy50-pending-measurement.md`,
  `2026-10-19-smp4-messungen-aus-root-claude-md.md`,
  `2026-10-20-libc370-215-lazy-grtfile-in-key0-window-s0c4.md` — unchanged, same reasons as in
  the 2026-11-02 entry.

## 2026-12-07 — weekly inbox run: VM/370 CE and CMS (new `mvs/vm-cms/` area)

Stacked on the open PR for the 2026-11-16 run (branch `ingest-2042-weekly`, itself stacked
on `ingest-1860-weekly` and `ingest-1454-weekly`), so that no ID is used twice. Eight new
inbox items of 2026-12-02, all from the cc370 CMS spike (`internals/vm-cms.md`, cc370 PR
#962 commit `9d38eff`; `internals/cms-module-format.md`, cc370 PR #963 commit `df7b828`).
Every claim was checked against those two documents. None of the container runs was repeated
for this ingest; each document says so in `sources:`.

Rule change, for the board: VM/370 is a new platform. `vm370` is added to the platform enum
of `tools/kb-lint.py` and to `CLAUDE.md` §1.4 and §4, and `mvs/vm-cms/` (ID prefix
`MVS-CMS`) is added to the §3 tree. Separate commit, so it can be taken or dropped on its own.

Created:

- **`MVS-CMS-0001`** — the CMS level is Community Edition V1 R1.2; the image tag 1.6.12 names
  the image, not CMS.
- **`MVS-CMS-0002`** — `Ready;` / `Ready(nnnnn);` is the return code in R15 of the program.
- **`MVS-CMS-0003`** — a MODULE is an absolute image at X'20000'; a caller of another MODULE
  needs `origin 30000`.
- **`MVS-CMS-0004`** — which MACLIB holds which macro; WAITRD is in none of the 14.
- **`MVS-CMS-0005`** — GCCLIB's GLOBAL lines, its own macros, and no GCCLIB MACLIB on the image.
- **`MVS-CMS-0006`** — the CMS `ASSEMBLE` deck and the `as370` deck of the same statements
  differ only in 12 bytes of the END card.
- **`MVS-CMS-0007`** — a binary TEXT deck reaches CMS only through an EBCDIC reader
  (`devinit 00c ... sockdev ebcdic eof`).
- **`MVS-CMS-0008`** — X'75' under CP: only SDL Hyperion with both TCPIP facilities enabled
  before the IPL; Spinhawk lacks the opcode.

Changed: `MVS-TCP-0001`, `0004`, `0005`, `0007` (`related:` only, → `MVS-CMS-0008`).
Also changed, a scrub and no content change: internal tracker ids removed from `ECO-0020`,
`MVS-SMP-0014`, `MVS-SMP-0015`, `MVS-DASD-0003` and from three headings of this log
(policy of knowledge PR #15).

No conflicts raised. The existing X'75' documents (`MVS-TCP-0001`, `0004`, `0005`, `0007`)
agree with `MVS-CMS-0008`; the M5 restart result there holds for a build that contains
hyperion#885, as `MVS-TCP-0005` says.

Left out of the documents, because the sources do not carry them: the image digest and push
time, the remark that an earlier planning text said 1.1.2, and the TSOMAC column of the
macro table of the inbox note.

Left in the inbox, unchanged:

- `2026-11-06-wally-ispf-dynamic-area-attributes-measured.md` and
  `2026-11-06-smp4-pts-reject-indicator-restore-reapply-measured.md` — same reasons as in
  the 2026-11-16 entry.
- `2026-10-17-eco0004-ieavsy50-pending-measurement.md`,
  `2026-10-19-smp4-messungen-aus-root-claude-md.md`,
  `2026-10-20-libc370-215-lazy-grtfile-in-key0-window-s0c4.md` — unchanged, same reasons as in
  the 2026-11-02 entry.

## 2026-12-22 — weekly inbox run: CMS LOAD (library phase, placement, weak externals, pseudo-registers)

Sources: four inbox items of 2026-12-02, all from cc370 PR #990 (merge commit `957b63d`,
`internals/cms-module-format.md`, `ld370` CMS MODULE writer). Every claim was checked against
the committed probe files of that commit (`ld370/tests/cms/fixtures/probes/`): the console
logs, the LOAD MAPs and MODMAPs, and the MODULE records, whose header, image and loader table
were decoded for this ingest. None of the guest runs was repeated; each document says so in
`sources:`. All numbers in the four items agree with the records. The text of
`internals/cms-module-format.md` section 7 was read against the records as well.

Created:

- **`MVS-CMS-0009`** — `LOAD` searches the `GLOBAL TXTLIB`s after the decks: `NOAUTO` is only
  `FLAG2 X'10'`, `NOLIBE` ends the search, the first library in `GLOBAL` order that holds a
  name wins.
- **`MVS-CMS-0010`** — `LOAD` places CSECTs in ESD order on the next doubleword; `REFINFO` is
  load address minus assembled address, `REFNEG` marks a negative factor.
- **`MVS-CMS-0011`** — a `WXTRN` name is never searched in a TXTLIB and does not set `UNRES`;
  a later strong reference voids the weak table entry.
- **`MVS-CMS-0012`** — pseudo-registers take no image space; a Q-constant is the offset, `CXD`
  the final cumulative length; a later larger definition enlarges a PR in place and the PRs
  after it overlap.

Changed: `MVS-CMS-0003`, `0005`, `0007` (`related:` only).

Two points where the inbox note and the cited internals document differ, settled by the
record, not by choosing a document:

- `internals/cms-module-format.md` section 7 prints `REFINFO FFA000` for the section `O3`
  (`START X'30000'`). The MODULE record of probe `org/p3` has `FF0000`, which is
  `X'20000' - X'30000'` modulo 2^24. The inbox note had `FF0000`. `MVS-CMS-0010` names the
  difference. The wrong value is in the cc370 document and is not a KB conflict.
- The inbox note wrote `PRHOLD` as a word (`00000018`). The header table of the same
  document makes it a halfword at +36, and the record has `0018`. `MVS-CMS-0012` has the
  halfword.

No conflicts raised. `MVS-CMS-0003` ("a MODULE has no relocation data") and the new notes do
not contradict each other: `REFINFO` is a field of the loader table, which `LOAD` uses to
place sections, not a relocation list in the MODULE.

Left in the inbox, unchanged (nothing new to check against; the reasons stand):

- `2026-11-06-wally-ispf-dynamic-area-attributes-measured.md` and
  `2026-11-06-smp4-pts-reject-indicator-restore-reapply-measured.md` — same reasons as in
  the 2026-11-16 entry.
- `2026-10-17-eco0004-ieavsy50-pending-measurement.md`,
  `2026-10-19-smp4-messungen-aus-root-claude-md.md`,
  `2026-10-20-libc370-215-lazy-grtfile-in-key0-window-s0c4.md` — same reasons as in the
  2026-11-02 entry.

## 2026-12-28 — weekly inbox run: SMP and V8 sysgen, JES2 and Wally ISPF, libc370 and SVC 99, multiprocessor and emulators

Sources: 35 new inbox items of 2026-10-22 to 2026-12-27 and the five carried over. Claims were
checked against the public sources the items cite. No container or guest run was repeated; where
the inbox note is the only record of a measurement, the document's `sources:` says so. Material
from private repositories that goes beyond the notes was not taken into the documents.

Created (66):

- **`CF-2026-004`** — Does Wally ISPF's SELECT CMD(%name parm) drop the last parameter character on MVS/CE?
- **`CF-2026-005`** — Does a ZPF07 stored in the application profile change what PF7 does in a Wally ISPF dialog?
- **`ECO-0030`** — TK5 Update 5 ships NJE38 2.5.0 installed but not started — check an image with LISTCAT and LNKLST00, not with a dslevel listing
- **`ECO-0031`** — BREXX/370 NJE38 functions — since 3.0.0 they need SVC 244 (FACILITY SVC244), not an APF-authorized BREXX; earlier builds abend
- **`ECO-0032`** — BREXX/370 3.1.0 on a system without TSO RECEIVE (Jay Moseley V8) — RECV370 restores the XMIT files from an unlabelled tape, the rest installs as documented
- **`ECO-0033`** — An unbounded "until ./sysgen.py --CONTINUE" retry turns a permanent error into a CI run that hangs until the 6-hour cancel
- **`ECO-0040`** — libc370 before 2.26.0 — __fabandon() after an fclose() that abended in CLOSE frees the stream's buffers a second time
- **`ECO-0041`** — libc370 before 2.27.0 — on two CPUs cthread_create() can free the handle of a thread that ended at once (S43E, SA03, S0C4)
- **`ECO-0042`** — libc370 2.23.0 to 2.28.0 — pow() with an integral exponent calls log() on every call, which made BREXX/370 real arithmetic about 2.4 times slower
- **`ECO-0043`** — mbt deploy builds again before it deploys — a toolchain selected through PATH must be in effect for deploy as well as for build
- **`ECO-0044`** — libc370 does not build with LIBC370_OPT=-O2 — a fixed label inside __asm__ is emitted twice
- **`ECO-0045`** — There is no NERP below OFTP 1.4 — a sender at 1.3 or 1.2 is never told that a relayed file failed further on
- **`ECO-0046`** — Below OFTP 1.4 the date and time stamps are YYMMDD and HHMMSS — an EERP cannot be matched on the ten-digit 1.4 time
- **`ECO-0047`** — Testing OFTPD against Oftp4Net — partner behaviour that makes a session fail or look wrong without an OFTPD defect
- **`ECO-0048`** — libc370 before 2.30.2 — tmpnam() and tmpfile() start at TMP00001 in every C runtime, and concurrent use in one address space abends S213-04
- **`MVS-CMS-0013`** — What VM/370 CE's CP expects of the ECPS:VM virtual interval timer assist — real code X'0100', assumed with the CP assist, and a timer word that follows page 0
- **`MVS-CMS-0014`** — Hercules ECPSVM on VM/370 CE — the timer assist gives no CMS blips, and Hercules runs DSP1 and DSP2 despite CE's free trap unless NOTRAP is set
- **`MVS-CMS-0015`** — After EVMA's SIO and SIOF exits CP reloads the guest's PSW from PROPSW — a partial assist must store it, or the guest resumes at a stale address
- **`MVS-CMS-0016`** — If ACCESS is the first CMS command after IPL CMS, the A disk is not accessed
- **`MVS-DASD-0005`** — Set Sector beyond the last sector of the track is a command reject on a real 3880 or 3830 — Hercules and Ferrite accept it
- **`MVS-DASD-0006`** — MVS/CE 4.0 and 4.1 catalog management sends Set Sector values beyond the last sector of a 3380
- **`MVS-HERC-0002`** — A line entered on a Hercules 3215-C console can be lost without MVS ever seeing it — too early for NIP's read, or while MVS is writing
- **`MVS-HERC-0003`** — Hercules without the fix of 2026-11-14 can raise the PCI of a write CCW twice — JES2 4.0 then loses blocks of 24 print lines
- **`MVS-HERC-0004`** — Automating tape mounts under Hercules — MVS asks in three forms, and a second devinit of the mounted tape during OPEN abends 137-0C
- **`MVS-HERC-0005`** — The TK4- JES3 system runs on the Ferrite emulator — paging on 3340-70, data sets on 3375, 3380-E and 3390-2, read-only bases with shadow files
- **`MVS-HERC-0006`** — Operating the TK4- JES3 system from the console — the IEA101A reply, the warm start, the reader and the writer
- **`MVS-JCL-0003`** — The name of a temporary data set from SVC 99 is built from date, second and job name — address spaces with one job name collide with error 0210
- **`MVS-JCL-0004`** — Within one job a temporary data set name is accepted only once per volume — error 4704, and without a volume each further one goes to another volume
- **`MVS-JCL-0005`** — When no volume has room, SVC 99 for a new temporary data set waits on IEF238D — with S99NOMNT it returns error 0218 at once
- **`MVS-JCL-0006`** — Two tasks of one address space can both allocate one temporary data set name on VIO — when one frees its DD, the other's next OPEN abends S213-04
- **`MVS-JCL-0010`** — IEBUPDTE — PARM=NEW without SYSUT1 replaces existing members with ./ ADD; PARM=MOD refuses the ADD (RC 4), and PARM=NEW refuses ./ REPL
- **`MVS-JCL-0011`** — A line "/* REXX */" in column 1 ends DD * in-stream data — carry an exec with DD DATA,DLM=
- **`MVS-JES2-0003`** — JES2 4.1 — a program reads initiators and printers only by issuing $DI and $DU,PRTS and parsing the answer from the master trace table
- **`MVS-JES2-0004`** — JES2 4.1 — on the execution queue JQETYPE holds the job class, and $T changes it there while JCTCLASS keeps the old one
- **`MVS-JES2-0005`** — JES2 4.1 — the reader blanks JCTUSEID, also for jobs with USER=; the owner is in the internal text
- **`MVS-LNK-0007`** — dsn(volser) in LNKLST00 needs usermod MS00100 in IEAVNP03 — without it the parenthesis is part of the data set name (IEA327I)
- **`MVS-LNK-0010`** — An AC(1) job step program from an APF-authorized library is fetched into key-0 storage — in key 8 it abends S0C4 when it stores into itself
- **`MVS-LNK-0011`** — The storage size of a load module is PDS2STOR, three bytes at offset 10 of its PDS directory user data
- **`MVS-LNK-0012`** — The 32768th LOAD of one module without a DELETE fails with completion code 906
- **`MVS-SEC-0014`** — install_rakf.jcl of RAKF 2.0.0 runs on Jay Moseley's V8 unchanged — several steps end RC 12 by design, it replaces V8's JLM0003, and it needs BREXX.CURRENT.RXLIB
- **`MVS-SEC-0015`** — Under RAKF 2.0.0 a batch job without USER= runs as PROD (RAKF0011I) and cannot update SYS1.PARMLIB (S913); a wrong password stops the job at IEF722I
- **`MVS-SMP-0018`** — A FUNCTION that requires a usermod which cannot be accepted applies cleanly and fails ACCEPT with RC 12 unless BYPASS(REQ) is given
- **`MVS-SMP-0019`** — A load module entry exists only in the CDS — DEL LMOD under UCLIN ACDS is HMA2762 and RC 08; the statements after it in the block still run
- **`MVS-SMP-0020`** — A product installed through DD LINKLIB is written to SYS1.LINKLIB by a later SYSMOD or RESTORE run with the plain SMP procedure — RC 0, the product library untouched
- **`MVS-SMP-0021`** — RESTORE of a usermod ends RC 12 (HMA3022) while a SYSMOD it requires or supersedes is only applied — accept those first, or restore them in the same list
- **`MVS-SMP-0022`** — A usermod with a higher REWORK installs over the applied one without RESTORE — REJECT and RECEIVE, then APPLY; LIST CDS does not show the new rework date
- **`MVS-SMP-0023`** — Jay Moseley's installMVS V8 — MS00100 at REWORK 20230906, ZP60038 at 20190727, ZP60017 without rework, UY16532 applied and not accepted
- **`MVS-SUP-0004`** — Outstanding replies — the UCM is readable in key 8, the OREs behind UCMRPYQ are not; copy them in key 0
- **`MVS-SUP-0005`** — SVC 109 — NIP fills the ESR table from IGX000nn modules in SYS1.LPALIB at an IPL with CLPA
- **`MVS-SUP-0010`** — After a recovered S B14 from the STOW inside CLOSE the DCB is closed and the DD can be unallocated
- **`MVS-SUP-0011`** — A queue with a single reader still needs the writers' protocol — an unlocked dequeue lost requests on two CPUs
- **`MVS-SUP-0012`** — Authorizing a load library on TK5 takes an entry in SYS1.PARMLIB(IEAAPF00) and an IPL
- **`MVS-SUP-0013`** — With a second CPU an ATTACHed subtask can end before its creator has stored ATTACH's results — a one-CPU system never shows it
- **`MVS-SUP-0014`** — GETMAIN in subpool 0 returned old contents only from a freed area without a whole page — a test with large areas can hide an uninitialised word
- **`MVS-SUP-0020`** — MVS 3.8j with two CPUs can put both CPUs into the enabled wait with work queued — the lost wakeup, its three shapes and its rate
- **`MVS-SUP-0021`** — The dispatcher's release of the local lock hands it to a suspended SRB and queues the SRB without signalling any CPU — both CPUs can then wait
- **`MVS-SUP-0022`** — A NIP SRB runs its last instructions in storage that the task it POSTed gives away — disabled wait 064-09 on a two-CPU IPL
- **`MVS-SUP-0023`** — MVS/CE nucleus CSECTs at run time are not at their link-map addresses — runtime bases and the words to read at a two-CPU stall
- **`MVS-SUP-0024`** — Before the SRM's first MPL adjustment a batch job can be swapped out, and the swap-out stays in transit while a READ is open — the job hangs until data arrives
- **`MVS-TSO-0011`** — Wally ISPF 2.2 — an attribute in the last column of a panel body line is lost when the line has an expand pair; in a dynamic area it is sent
- **`MVS-TSO-0012`** — Wally ISPF 2.2 — a dynamic area gets its colour row by row, intensity carries across rows, and a shadow variable had no effect
- **`MVS-TSO-0013`** — Wally ISPF 2.2 — on a 24x80 screen the data stream of one write is cut at 3584 bytes, the rest goes out as nulls
- **`MVS-TSO-0014`** — Wally ISPF 2.2 — the scroll keys and PF5 reach a SELECT PGM dialog as ZVERB UP, DOWN, LEFT, RIGHT, RFIND, without a command table
- **`MVS-TSO-0015`** — Wally ISPF 2.2 — a dynamic area fills the screen and returns typed input and cursor position, but only one per panel
- **`PM-2026-005`** — BREXX/370 3.0.0 was 20 % slower on REXXCPS than V2R5M3 — the C library's pow(), not the interpreter or the compiler
- **`PM-2026-007`** — Lost print lines on the MVS 3.7 starter system — Hercules raised a PCI twice

Changed, besides `related:` links:

- `MVS-JES2-0001` — "neither image has NJE38 data sets" was wrong for TK5.
- `MVS-LNK-0006` — the volser form in `LNKLST00` needs usermod `MS00100`.
- `MVS-SMP-0010` — mbt 3.0.0 writes the predecessor's DDs; the measured upgrade cases added.
- `ECO-0008` — a `HASPSSSM` line quoted as IBM code belongs to a third-party modification.
- `ECO-0001`, `CF-2026-001` — new evidence: with the library in the APF list, `AC(1)` carries
  load, and the entry is not harmless for a module with writable statics. Both stay open.
- `ECO-0014`, `MVS-JES2-0002`, `MVS-SEC-0011` — one addition each.
- `MVS-TSO-0009`, `MVS-TSO-0010` — status `disputed`.

Conflicts raised: **`CF-2026-004`** (`SELECT CMD(%name parm)` cut on MVS/CE: reproduced
2026-11-16, not reproduced 2026-12-15) and **`CF-2026-005`** (whether a stored `ZPF07` changes
what PF7 does).

Inbox:

| Inbox file | Result | Documents |
|---|---|---|
| `2026-10-17-eco0004-ieavsy50-pending-measurement.md` | left unchanged: waits for a measurement on MVS; the new multiprocessor notes do not settle its three points | - |
| `2026-10-19-smp4-messungen-aus-root-claude-md.md` | left unchanged: the APF volser and orphan claims are still not verifiable | - |
| `2026-10-20-libc370-215-lazy-grtfile-in-key0-window-s0c4.md` | left unchanged: the two side claims are not measured | - |
| `2026-10-22-libc370-aclose-double-freemain-after-abended-close-measured.md` | ingested | ECO-0040, MVS-SUP-0010 |
| `2026-10-26-ufsd-151-two-cpu-queue-loss-apf-start-on-tk5-pds2stor-sizes-measured.md` | ingested, split in three | MVS-SUP-0011, MVS-SUP-0012, MVS-LNK-0010, MVS-LNK-0011 |
| `2026-10-27-attach-race-2cpu.md` | ingested | MVS-SUP-0013, ECO-0041 |
| `2026-10-31-tk5-nje38-installed-not-started-brexx-nje-subtask-measured.md` | ingested | ECO-0030, ECO-0031 |
| `2026-11-01-ms00100-linklst-volser-usermod-smp-prereq-zp60017-unrelated-measured.md` | ingested | MVS-LNK-0007, MVS-SMP-0018 |
| `2026-11-01-smp-linklib-dd-follow-up-sysmod-restore-upgrade-measured.md` | ingested | MVS-SMP-0020, extends MVS-SMP-0010 |
| `2026-11-05-brexx-611-rexxcps-libc370-pow-log-measured.md` | ingested | ECO-0042, ECO-0043, ECO-0044, PM-2026-005 |
| `2026-11-05-oftp-1x-interop-oftp4net-levels-4-2-1-no-nerp-below-14-eerp-time-measured.md` | ingested | ECO-0045, ECO-0046, ECO-0047 |
| `2026-11-06-smp4-pts-reject-indicator-restore-reapply-measured.md` | partly; trimmed to what is still not checked | MVS-SMP-0021 |
| `2026-11-06-wally-ispf-dynamic-area-attributes-measured.md` | ingested (carried over until now; sdsf#25 reproduced most of it) | MVS-TSO-0011, MVS-TSO-0012, MVS-TSO-0014, MVS-TSO-0015 |
| `2026-11-08-wally-ispf-pf5-rfind-zverb-measured.md` | ingested | MVS-TSO-0014 |
| `2026-11-09-jes2-initiators-printers-only-via-display-commands-measured.md` | ingested | MVS-JES2-0003 |
| `2026-11-09-ucm-reply-queue-ore-fetch-protected-key0-measured.md` | ingested | MVS-SUP-0004 |
| `2026-11-09-wally-ispf-dynamic-area-row-colour-and-shadow-measured.md` | ingested | MVS-TSO-0012 |
| `2026-11-10-esr-svc109-nip-fills-from-lpalib-measured.md` | ingested | MVS-SUP-0005 |
| `2026-11-10-iebupdte-parm-new-replaces-members-measured.md` | ingested | MVS-JCL-0010 |
| `2026-11-10-jes2-jqetype-holds-job-class-measured.md` | ingested | MVS-JES2-0004 |
| `2026-11-10-wally-ispf-screen-datastream-cut-at-3584-bytes-measured.md` | ingested | MVS-TSO-0013 |
| `2026-11-11-jes2-jctuseid-blank-owner-from-internal-text.md` | ingested | MVS-JES2-0005, corrects ECO-0008 |
| `2026-11-12-mp-lost-wakeup-local-lock-ssrb-lsmq-mvs38j.md` | ingested | MVS-SUP-0020, MVS-SUP-0021, MVS-SUP-0023 |
| `2026-11-12-smp4-uclin-acds-del-lmod-hma2762-not-sticky-measured.md` | ingested | MVS-SMP-0019 |
| `2026-11-14-3215c-console-input-lost-before-893-and-while-mvs-writes-measured.md` | ingested | MVS-HERC-0002 |
| `2026-11-14-hercules-pci-raised-twice-jes2-40-loses-24-print-lines-measured.md` | ingested | MVS-HERC-0003 |
| `2026-11-14-jay-moseley-v8-ms00100-rework-uy16532-rec-app-mvsce-ci-hang-cause.md` | ingested | MVS-SMP-0023, ECO-0033 |
| `2026-11-14-mvs37-38-tape-mount-requests-three-forms-double-devinit-137-0c-measured.md` | ingested | MVS-HERC-0004 |
| `2026-11-14-postmortem-lost-print-lines-starter-system-pci-raised-twice.md` | ingested | PM-2026-007 |
| `2026-11-15-rakf-200-and-brexx-310-on-jay-moseley-v8-measured.md` | ingested | MVS-SEC-0014, MVS-SEC-0015, MVS-JCL-0011, MVS-SMP-0022, ECO-0032 |
| `2026-11-15-vm370-r6-ecps-timer-assist-and-evma-exit-state-measured.md` | ingested | MVS-CMS-0013, MVS-CMS-0014, MVS-CMS-0015 |
| `2026-11-18-set-sector-out-of-range-command-reject-3880-3830-mvsce41-measured.md` | ingested | MVS-DASD-0005, MVS-DASD-0006 |
| `2026-11-24-ieavnp05-nipsrbep-exit-in-freed-storage-064-09-measured.md` | ingested | MVS-SUP-0022 |
| `2026-11-30-tk4-jes3-on-ferrite-3340-paging-3375-shadows-measured.md` | ingested | MVS-HERC-0005, MVS-HERC-0006, MVS-CMS-0016 |
| `2026-12-17-mvsce-srm-early-swapout-ctc-read-and-nip-lock-window-measured.md` | ingested | MVS-SUP-0024, part in MVS-SUP-0021 |
| `2026-12-26-32768th-load-without-delete-fails-s906-measured.md` | ingested | MVS-LNK-0012 |
| `2026-12-26-getmain-subpool-0-returns-old-contents-only-without-a-whole-page-measured.md` | ingested | MVS-SUP-0014 |
| `2026-12-26-temporary-data-set-name-is-date-second-jobname-equal-jobnames-collide-measured.md` | ingested | MVS-JCL-0003, MVS-JCL-0004 |
| `2026-12-27-svc99-new-temporary-data-set-without-space-waits-on-ief238d-unless-s99nomnt-measured.md` | ingested | MVS-JCL-0005 |
| `2026-12-27-two-dds-with-one-temporary-data-set-name-free-one-and-the-other-opens-213-04-measured.md` | ingested | MVS-JCL-0006, ECO-0048 |
