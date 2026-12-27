# 2026-11-12 — MVS 3.8j, 2 CPUs: lost wakeup when the local lock is handed to a suspended SRB (MVS/CE 3.0.0)

Capture from the mvs38src project (source reading, load-module reading, dump
reading) together with the Ferrite project (dumps, PC-hit log). Ferrite-side context:
GitHub issue mvslovers/ferrite#19, section "A lost wakeup at NIP". Related, not
the same topic: `ecosystem/ECO-0004-cross-as-post-wait.md`,
`inbox/2026-10-17-eco0004-ieavsy50-pending-measurement.md`.

Status of every claim is marked: **measured** (dump / PC log / load-module
bytes), **source** (read in Dave Kreiss' MVSBLD source, no run), **candidate**
(hypothesis, not shown).

## Symptom (measured)

MVS/CE 3.0.0, 2 CPUs, sometimes stops before NIP's first console read (IEA101A):
both CPUs in enabled wait (PSW 070E0000 00000000), nothing runs. Seen on Ferrite
and on Hercules SDL 4.9.1, so not an emulator defect; rate depends on host
preemption of the CPU threads. An outside interrupt (e.g. `D A,L` on Hercules)
restarts it.

## Method

- Ferrite scratch build (fa3a0d0, not committed) with an operator command that
  writes all 16 MiB absolute storage + both CPUs' prefixes/PSWs to a file, and a
  PC-hit log (`FERRITE_PCLOG=addr,addr,...`, every instruction goes through the
  step; each hit logged with a global sequence number, CPU and 16 GPRs; ring of
  the last 20000 hits written as `FILE.pclog`).
- A BREXX batch job scanned storage 0..X'80000' with `STORAGE()` for the CSECT
  eyecatchers and printed bytes at trace addresses (working files
  `nucleus_scan.jcl`, `nucleus_scan.txt`, not in a repository).
- Load-module side (mvs38src project, read-only on a scratch copy made with
  `ferrite dasd copy FROM TO --format ckd --compress none` of
  `ferrite-media/MVSCE/DASD/mvsres.3350`): a small Python reader walked VOL1 ->
  VTOC -> SYS1.NUCLEUS directory -> member IEANUC01 (TTR 98/12) and IEAVNIPM
  (TTR 140/8); CESD records give link-map addresses, text records are matched by
  bytes against runtime storage. Link-map addresses are NOT runtime addresses:
  NIP relocates CSECTs, each has its own base.
- `dumpread.py` (a working tool, not in a repository): prints PSA/LCCA/PCCA of both CPUs,
  the ASCB queue with TCB chains, the DISP lock word and the SRB queue heads from
  a dump given the two prefixes (FEE000, FEB000). Field offsets taken from the
  macros via `as370 --sym` (see "Offsets" below).
- Sources: Dave Kreiss' MVSBLD (`IEAVEDS0`, `IEAVEMS0`, `IEAVEEXT`, `IEAVELK`,
  `IEAVESC0`, `IECVPST`, `IEAVTRV`, `IEAVNIPM`, `IEAVSY50`, `IEAVEPCR`,
  `IEAVTRCE`), AMACLIB macro `SCHEDULE`, `IHALCCA`/`IHAASCB`.

## Runtime CSECT bases, MVS/CE 3.0.0 nucleus (measured, same at every IPL)

| CSECT | base | note |
|---|---|---|
| IEAVESVC | 00C960 | SVC FLIH = +38 (00C998) |
| IEAVEDS0 | 00EA58 | UZ30139 07/17/80; IEA0DS +1A (EA72); wait LPSW +746 (F19E); task LPSW +D2C (F784); DS05C5 hook MC +70C (F164) |
| IEAVEEXT | 0306E8 | UZ24824; external FLIH 030702 (+1A); EXINRTN LPSW PSAEXPS1 0308A4 (+1BC); BR R15 to dispatcher 030902 (+21A) |
| IEAVEPC | 0309C8 | |
| IEAVEIO | 031530 | I/O FLIH 03154A (+1A) |
| IEAVELK | 00D808 | UZ37599 07/02/81 (lock manager + IEAVSPCR entry) |
| IEAVETCL | 04E898 | |
| IEAVESC0 | 0541E8 | IEAVESC1 +16, IEAVESC2 +C6 are entry labels inside it |
| IEAVTRCE | 00D3D8 | TRDISP at +1C4 (D59C): the wait-entry trace call from DS05C |
| IEAVEPCR | 054760 | IEAVEFRE (suspended-SRB RMTR) = 054780 |
| IEAVEAC0 | 04A5A8 | |
| IEAVEDR | 04C6D0 | the only SIGP at +70 = 04C740 (04C744 is the BZ after it) |
| IEAVERI | 04C968 | |
| IEAVERP | 04CC68 | entry = call target of RPSGNL |
| IEAVEMS0 | 04E118 | UZ18157 04/..; TM LCCADSF2 at +132/+190; CLC ASCBDP (@ZA18849) +19C = 04E2B4 |
| IEAVTRV | 045350 | translate real to virtual, length 98 |
| IECVPST | 014820 | IOS "POST STATUS", runs as an SRB |
| IEAVNIPM | 1E02C8 | NIP; WAIT ECB=NPMECB SVC at +140E (1E16D6), resume 1E16D8 |

Method: bytes of the load-module text matched in runtime storage (e.g.
`D500E02B102B` = CLC ASCBDP occurs once in IEANUC01 and gives IEAVEMS0 exactly).
Control-record format used: `03 00 | .. | 06 aaaaaa 40 llllll` = text address and
length of the following text record.

## Corrections to the first reading (kept because they cost time)

- X'014820' is **not** NIP code. The 24 bytes there equal the start of IECVPST
  (SETFRR A on the current FRR stack). NIP is IEAVNIPM at 1E02C8.
- The LPSW at F784 is the *task* dispatch LPSW (DS09), not the wait LPSW; the wait
  LPSW is at F19E, F164 is the GTF hook before it.
- DS09 is at F538 (not F53A).
- PSA+X'208' is PSAPCCAV (this CPU's PCCA), not an LCCA vector.
- In the first signature file, IEAVTRV's first bytes were wrongly labelled
  IEAVEIPR (matched by length 152).

## Mechanism A (measured + source) — the main finding

Dumps: in all 24 stalls of series hunt2 the master ASCB (01C178, ASID 1) has
`ASCBLOCK = 7FFFFFFF`, an SRB on the LSMQ (`1D658`), SRBS 1 or 2, DISP lock
(word at 0523A8) free, GSMQ empty, both CPUs in the wait ASCB/TCB (PSATNEW/TOLD
1CB50, PSAANEW/AOLD 1CA50), LCCADSF2 = 10 (LCCADSRW). Healthy reference at
IEA101A: LOCK 0, LSQH 0, LSMQ empty.

Meaning of `7FFFFFFF` (source: IEAVELK `SUSPNDID`, `SPCRSPID`, IEAVELKR
`SUSPID`): the SUSPEND ID — the local lock is owned by a *suspended SRB* (SSRB).
It is neither a CPU id nor `DSINTPID` (interrupted local supervisor).

Path (source, IEAVEDS0 / IEAVELK line numbers of MVSBLD):
1. IEAVEDS0 DS09 (3009) holds the local lock (obtained in DS08X) and scans the
   TCB chain; no ready TCB.
2. DS092/DSLOCK2 (3068): `CDS` on ASCBLOCK+ASCBLSQH to free the lock if the
   suspend queue is empty. It is not: an SRB (here NIP's own post SRB, see below)
   is queued on `ASCBLSQH` (ASCB+84) waiting for the local lock.
3. `BALR R14,R11` to IEAVELK `LRELDISP` (1672, "used by DISP only") ->
   `LLRELSRB` (1774) -> `LLRSRBLK/LLRCSDEQ` dequeue the SSRB -> `LLRSPNID` (1805):
   `L R6,SUSPNDID; ST R6,ASCBLOCK`, `OI SSRBFLG1,SSRBLLH`, `SCHEDULE SRB=(7)`
   -> `B LLRELNDP` (return). The memory switch (`LLRELMS`/`LLRELMS2`) is only on
   the *free-lock* branch (queue empty and ASCBS2S, or ASCBTCBS > ASCBCPUS,
   lines 1713-1718); the hand-over branch never calls it.
4. `SCHEDULE` (AMACLIB `SCHEDULE`, 30 lines) is only a `CS` loop pushing the SRB
   on `CVTLSMQ`/`CVTGSMQ`; it signals nobody. The only automatic wake for
   scheduled SRBs is `WAKEUP` in IEAVESC1, which serves GLOBAL SRBs and signals
   CPUs whose PSAAOLD = wait ASCB.
5. The dispatcher continues at DSLOCK25: DSSAVE, DISP lock, DS093
   (`C R5,PSAANEW` vs PSAAOLD), DS054 scan, DS05B wait setup. The LSMQ is tested
   only at DS04 (entry), DSRT0173 (SRB return) and in the rescan DS08B2 (needs
   LCCADSRW on, which DS05C sets only *at* going to wait, and DS08B2 consumes on
   the next wake). Nothing re-tests the LSMQ after step 3 on the way into the
   wait. The other CPU, which went idle before the push, is never signalled.

Who the SRB is (measured/source): dumps show 64-byte SSRBs with `SRBRMTR =
00054780 = IEAVEFRE` (IEAVEPCR's suspended-SRB RMTR), SRBASCB 01C178, SRBPTCB
0001C360 (the NIP master TCB) and saved PSW 070C0000 001E172A (= IEAVNIPM
+1462, right after the `SETLOCK OBTAIN,TYPE=LOCAL,MODE=UNCOND` NPSET1 in
NIPM's NPSRBRTN, source IEAVNIPM lines 3095-3130). In a second shape (stall-i1-r97)
LSQH holds a second SSRB (FF1060) behind the one on the LSMQ (FF0D68). IEAVNIPM
`NIPSCHED` schedules an SRB and `WAIT ECB=NPMECB` (source 2958-3070, WAIT at
3068); the SRB routine posts the ECB by branch entry under the local lock.
TCB 01C360's RB old PSW = 070C0000 001E16D8 = just after that WAIT SVC.
The external interruption seen earlier at 014820 (IECVPST, an SRB with
LCCASRBM set) is returned directly to the SRB by IEAVEEXT EXINRTN (designed
path), so it is not an error.

PC-hit log confirmation (series hunt2: FERRITE_PCLOG with 44 addresses; stall =
"no NIP read within 30 s"): 3822 IPLs, 3798 pass, **24 stalls**. Classification
(`classify.py`: is the last LSMQ push `00DC46` after the last LSMQ test
`00EAAE`/`00EC86`/`00EDA8` of either CPU): **21 clean**, 3 where the test comes
1-3 sequence numbers after the push (i2-r442 1855/1856, i3-r209 1251/1252,
i4-r4 1465/1468); the sequence number is taken at instruction start, so these
are inside one instruction's width (a host thread preempted between taking the
number and doing the CS). Files (not in a repository): `hunt2/classification.txt`,
`stall-*.bin`, `stall-*.bin.pclog`, `hunt*.out`.

Best sequence, stall-i3-r145 (global sequence numbers):
- CPU 0: 1941 DS04 LSMQ test (empty), 1946 DSRT0173 LSMQ test (empty),
  1949-1953 DS05B..DS08B2, 1954 OI LCCADSRW, 1956 wait LPSW.
- CPU 1: 1938 DS09, 1939 DS092 CDS ASCBLOCK, 1947 LK CDS release,
  1952 LK `ST 7FFFFFFF`, 1957 LK `CS` onto the LSMQ (R1 = 00FF0D68,
  R15 = 0001D658 = CVTLSMQ), 1958-1960 DS093 L PSAANEW / C PSAAOLD / BNE,
  1961-1964 DS05B..DS08B2, 1965 OI LCCADSRW, 1967 wait LPSW. No LSMQ test after
  its own push, no SIGP.

Earlier series without the PC log (`hunt/hunt*.out`, not in a repository): 6446 pass + 39 STALL = 6485 IPLs; 39 of 40 dumps are pattern A.

The sender's last IEAVEMS0 call before the stall: SIGP taken (04E2D0) in 4 of 6
logged stalls, the ZA18849 shortcut (no SIGP) in 2: not the deciding step in A.

Log addresses used (runtime): IEAVEMS0 04E118, 04E2A8, 04E2B4, 04E2BA, 04E2D0,
04E2EE; IEAVEDS0 00EA72, 00EAAE, 00EB06, 00EB3A, 00EC86, 00EC94, 00ECB0, 00EDA8,
00EDC2, 00F06C, 00F0C2, 00F0F4, 00F104, 00F110, 00F148, 00F164, 00F19E, 00F538,
00F56C, 00F590, 00F594, 00F784; IEAVELK 00DB7C (CDS release), 00DB88, 00DB94,
00DC18 (ST SUSPNDID), 00DC46 (CS onto LSMQ in LLRELSCH), 00DC72 (MEMSW call),
00E786 (IEAVSPCR store); IEAVESC0 0542AE, 05435A, 054338; IEAVEEXT 03083A,
0308A4, 030902; IECVPST 014820.

## Pattern B (first dump only; see "Patterns B and C with the PC log" below, which supersedes the "not yet observed")

One dump (stall-i2-r185, series hunt): master ASCB TCBS 1, CPUS 0, LOCK 0,
SRBS 0, TCB 01C360 ready (RBWCF 0, XSCT 0), GSMQ/LSMQ empty, DISP lock free,
both CPUs in the wait ASCB. A pure lost wakeup of a ready TCB. **Candidate
(not shown):** `@ZA18849` in IEAVEMS0 skips the SIGP when the target CPU's
PSAAOLD has priority >= the input ASCB's (CLC ASCBDP at 04E2B4, BNL at 04E2BA).
A CPU that has just finished scanning the master's TCBs (DS09/DS092, PSAAOLD
still = master, ASCBCPUS already decremented by DSSAVE) and waits for the DISP
lock would then get PSAANEW = PSAAOLD = master, see "no memory switch" at DS093
and scan only below the master. Prediction for the PC log: an IEAVEMS0 call with
04E2B4 followed by 04E2BA taken to 04E2EE (no 04E2D0), the other CPU between
00F538 and 00F594. Not yet observed with the log on (series hunt3, which keeps
only non-A dumps, is running).

## Patterns B and C with the PC log (measured on Ferrite, read against the source)

Files (not in a repository):
`hunt4/keep/stall-i5-r2843`, `hunt4/keep/stall-i4-r3944`,
`hunt5/keep/stall-i4-r1167` (all three B) and `hunt6/keep/stall-i4-r753` (C); each had
`.bin`, `.bin.pclog`, `.labelled.txt`; the 16 MiB `.bin` dumps were removed later for
disk space, the rest remains; the harness can recreate them. Global sequence numbers below are those of the
`.labelled.txt` files (rechecked for the hits quoted).

Dump state, read with dumpread.py from the four dumps (checked): ASCB 01C178 LOCK 0,
SRBS 0, GSMQ/LSMQ empty, DISP lock word 0, both CPUs in the wait ASCB.
- B (the three first): TCBS 1, CPUS 0; TCB 01C360 XSCT 0, RBWCF 00 (ready); 01C660 and
  01C868 RBWCF 01.
- C: TCBS 0, CPUS 0; all three TCBs RBWCF 01, XSCT 40; the master ASCBSPL (ASCB+1C)
  points to 01C248 whose first words are `00000000 00000000 00FF8018 00FF8018`: one SRB
  on the local SPL (SPL+8/+C = system-priority level). In the healthy and B dumps this
  header is zero. SRB FF8018: SRBASCB 0001C178, SRBCPAFF X'8000' (CPU 0 only), SRBEP
  001E16EA (IEAVNIPM), SRBPARM 001E1750, SRBPRIOR 0 = NIP's own SRB that posts NPMECB
  (NIPM source: "LOCAL, SYSTEM PRIORITY, CPU AFFINITY").

Runtime addresses used (MVS/CE 3.0.0, base from byte match against the dump): IGC001
(IEAVSY50) 01DEA0: WAIT CS ASCBTCBS-- 01DFE0, STC RBWCF 01DFE8, ECB CS 01DFBC; POST
TCBREADY ST ECB 01E64A, CS ASCBTCBS++ 01E676 (L at 01E66E), STC RBWCF 01E67E/01E686,
CS ECB 01E692, BCT wait count 01E592. IEAVEDS0 00EA58: F5BE CS TCBXSCT set ACTIVE|cpu
(TCB pick, A000B54), F80E CS TCBXSCT clear ACTIVE and F81E CS ASCBCPUS-- (DSSAVE),
F708 CS ASCBCPUS++ (DS0935), F104 DS05B1, F0F4 DS05B, F078 L ASCBLOCK (DS0551), F0AA
L ASCBTCBS/F0AE C ASCBCPUS/F0B2 BH DS056 (DST063), F050 L ASCBSPL (DS055 quick LSPL
test, ST AOLD/ANEW at F068/F06C), F1F8/F20A SRBCPAFF test (DS0625), F266 (DS0628), F56C
CDS ASCBLOCK (DS092), F590 L PSAANEW (DS093), F5A4 L R8,ASCBFWDP, EDA8/EFC2 CS dequeue
LSMQ. Two labels in the ferrite tables were wrong in the first runs and are corrected
here: F80E/F81E are DSSAVE (shown as "set ACTIVE"/"CPUS++" in hunt5's labelled file),
and F06C is DS055's ST PSAANEW (shown as DS056 in hunt6).

### B (three stalls)

- i4-r1167: CPU 1 NIP TCB WAIT (SVC1, ECB wait bit, TCBS--, RBWCF) at 3416-3421. CPU 0:
  POST 3457-3462 (TCBREADY: ST ECB 3459, CS ASCBTCBS++ 3461, RBWCF = 0 3462); lock
  release and MEMSW 3465-3474 with `BNL` taken to MS031 (ZA18849: no SIGP);
  3479-3481 DS09 pick (F5BE, R1 80000040) and task LPSW (R15 6001DEC8, i.e. a BALR
  R15,R0 residue of IGC001); 3483 IEAPDS7 entry (R1 00FF8018, R8 001E16E2: the
  instruction at 1E16E2 is `0A0A`, SVC 10, after `0A01` at 1E16D6 = the WAIT; R1 = the SRB
  address, so this is probably NIP freeing its SRB, inference); 3486/3487 DSSAVE; 3488
  DS05B, 3504 WAIT LPSW. CPU 1 3482-3513: DS09 scanned the master while the TCB was
  ACTIVE on CPU 0 (CS fails), DS092 3497, DS093 equal 3502-3506, wait 3513.
- i4-r3944: CPU 0 releases the lock (TCBS > CPUS) and calls MEMSW (5367-5372); 5379 CLC
  ASCBDP, 5380 `BNL` taken, 5381 MS031: ZA18849 skips the SIGP; CPU 1 in DS09/DS092
  (5387-5389) then DS093 L PSAANEW/C PSAAOLD/BNE not taken (5401-5405) and waits (5412).
- i5-r2843: MS0 at 947 went from entry straight to MS031 at 949 (no 04E2A8/04E2B4/
  04E2BA/04E2D0 hits): no candidate CPU found, no SIGP. 956 CPU 0 task LPSW, 957 DS04.
- Established by the logs: the POST that readies the NIP TCB (TCBS++, RBWCF 0) is done
  under the master's lock; the release's MEMSW sends no SIGP (ZA18849 in two stalls, no
  candidate in one); after that each CPU's last look at the master (TCB ACTIVE on the
  other CPU, or lock held) misses the ready TCB; the CPU leaving DS092 sees PSAANEW =
  PSAAOLD and waits.
- Not logged in B: whether the dispatcher's DS0551 "lock held" skip (F078) took part (the
  hunt5 log did not contain F078).

### C (one stall, hunt6 i4-r753)

- CPU 0 DS0551 with the lock held (BZ not taken, L R8,ASCBFWDP: master skipped) 11230-
  11232, DS05B 11233; rescan 11241-11246 with lock 0, DST063 TCBS > CPUS (BH DS056)
  11247-11261, ST PSAANEW = master 11262, DS09 11264 (holds the master's lock). In DS09
  F5BE picks 11266, 11268, 11280: none dispatchable (RBWCF 1).
- CPU 1: WAIT SVC1 11249-11252 (TCBS--), lock release 11253, IEA0DS/IEAPDS7/DS04
  11256-11258, DSSAVE 11259/11260, LSMQ dequeue CS (EFC2) 11263, IEAVESC2 entry 11265,
  MEMSW call 11267, MS0 with `BNL` taken (no SIGP) 11269-11273 = the SRB moved from the
  LSMQ to the master's LSPL; DS05B 11274; 11281 F06C DS055 ST PSAANEW = master (CPU 1
  is in the SRB loop of the master's LSPL), 11283 DS05B, WAIT LPSW 11293.
- CPU 0: DS092 CDS 11282, DS093 equal 11287-11290, DS05B 11291, WAIT LPSW 11299.
- Source reading, not logged: DS0625 (F1F8/F20A) skips an SRB whose SRBCPAFF does not
  contain this CPU when another live CPU is in the mask; X'8000' = CPU 0 only, so CPU 1
  skips by design. DS093 equal does `L R8,ASCBFWDP; B DS054`: it continues below the
  current ASCB and never retests the ASCB's own LSPL (DS055), LSMQ or ready TCBs. The
  quick LSPL test (F050: SPL+4 | SPL+8) needs only the global dispatcher lock, not the
  local lock.

### Reading (A, B and C together)

Common core, from the source plus the logs: the DS092 -> DS093 "PSAANEW = PSAAOLD" path
leaves the current ASCB without retesting its own work, and IEAVEMS0's @ZA18849
shortcut (and the "no candidate" case) assumes that the target CPU, already in that
ASCB, will see new work. Work that arrives while a CPU is inside DS09 can be lost.
A: LSMQ SRB after the lock handoff; B: a ready TCB after POST; C: an affinity SRB on
the LSPL. This is an interpretation; the affinity skip in C and the DS0551 skip in B are
not logged steps. Counts: B 3 logged stalls (about 47000 IPLs in total;
hunt4 19392 pass + 115 stalls of shape A before its first B, hunt5 5614 pass + 58 A,
hunt6 4228 pass + 44 A), C 1. The pass/A counts were not recounted here.
Fix candidates stay as listed above (retest the current ASCB after DS092, i.e. DS055,
LSMQ, TCBS > CPUS, before the wait; or no ZA18849 skip while the target CPU is in its
dispatcher for that ASCB) and are analysis only, untested.

## Fix candidates (analysis only; nothing assembled, applied or tested)

Whether to fix this in MVS is deferred by the maintainer.
- (a) In IEAVELK after the `SCHEDULE` in LLRELSRB, instead of `B LLRELNDP` go
  to the memory-switch part of LLRELMS. Must enter *after* the four `ST
  R0/R1/R14/R15,PSALKR*` (LLRELMS + X'10'), else the caller's registers are
  overwritten with SCHEDULE's clobbered values. Alone it fixes only the case where
  the other CPU is the idle one (it gets the SIGP); if MS picks the releasing
  CPU it only sets PSAANEW.
- (b) In IEAVEDS0 after the release in DS092/DSLOCK25, force one rescan on the way
  into the wait: set LCCADSRW (`OI LCCADSF2,X'10'`) so DS08B2 rescans through
  DSRT01 (LSMQ test), or test GSMQ/LSMQ explicitly after DSLOCK3 before DS054.
  The two `NI` instructions there leave no room, so it needs a branch to a
  patch area. Fixes A for the releasing CPU regardless of the other one.
- For B and C (superseding the first wording, "target CPU has already left AOLD"):
  take the ZA18849 skip only when the target CPU is not in its dispatcher for the
  input ASCB (IEAVEMS0); or fix (b), a retest of the current ASCB (DS055, LSMQ,
  TCBS > CPUS) after DS092, which by the source would cover A, B and C. Untested.
- IEAVEDS0/IEAVELK are nucleus resident: a ZAP-style usermod to IBM modules (ZMG
  naming) and an IPL with a nucleus rebuild.
- No APAR/PTF is known for this and none is named here. MVS/CE's modules are the
  same levels as the source (IEAVELK UZ37599 07/02/81, IEAVEDS0 UZ30139
  07/17/80, MODID cards equal the nucleus eyecatchers), so no later fix is in
  MVS/CE. Whether IBM fixed it later (OS/VS2 SP, MVS/XA, 3.8 PTF after 1981)
  could only be answered from IBM's APAR database or a PTF tape.

## Offsets (hex; from the macros with `as370 --sym`, TCB/RB re-based to TCB/RB)

PSA: FLCCVT 10, PSAPCCAV 208, PSALCCAV 210, PSATNEW 218, PSATOLD 21C, PSAANEW 220,
PSAAOLD 224, PSASUP1 228 (PSAEXT 20, PSAIO 80, PSAPI 10, PSADISP 04), PSAEXPS1 240,
PSAHLHI 2F8, PSAPSWSV 300. LCCA: LCCASPN1 20C, LCCADSF1 21C, LCCADSF2 21D (SRBM 80,
GSRB 40, DSPL 20, DSRW 10), LCCAITOD 260. ASCB: FWDP 04, BWDP 08, SPL 1C, CPUS 20,
ASID 24, SEQN 26, DP 2B, FLG1 67, ASXB 6C, SWCT 70, DSP1 72, FLG2 73, SSRB 74,
SRBS 76, TCBS 7C, LOCK 80, LSQH 84. TCB: RBP 00, FLGS4 20, TCBTCB 74, XSCT F0
(CCPVI F2), AFFN 112. RB: OPSW 10, WCF 1C. CVT: TRACE 190, ASCBH 234, CSD 294,
PCCAT 2FC. IEAVEDS0 constants (pointers!): DSWTCB F9E0, DSWASCB F9E4, DSGSMQ F9D4,
DSLSMQ +4, DSGSPL +8, DSDISPLK F9F8 (value 000523A8 = address of the lock word),
DSINTPID FA34.

## Not established

- No APAR; patterns B and C rest on four logged stalls and a source reading (see above); the Hercules side was not analysed beyond
  "same symptom".
- IEAVSY50/EP names of the page-suspend path were not traced; the suspended
  SRBs are identified only by RMTR = IEAVEFRE and the saved PSW in IEAVNIPM.
- The 39/6485 series count is from `hunt/hunt*.out` (6446 pass + 39 STALL),
  other numbers above were counted from `hunt2/classification.txt` and
  `hunt2/hunt*.out`.
