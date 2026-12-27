# 2026-10-26 — UFSD 1.5.1: 2-CPU queue loss, APF start on TK5, load-module size from PDS2STOR (measured)

Three findings from the UFSD 1.5.1 release work. They are independent; split on ingest.

Sources: ufsd#159, PR #162 (queue-loss fix); ufsd#142, PR #158 (pool ABA fix,
stress runs and QA); the release-candidate install on TK5. Commits are from the public ufsd repository.

Platform: mvs38j. Part 1 ran on MVS/CE, parts 2 and 3 on TK5 (Update 5).
All runs were in **throwaway containers**, started for the run and removed after it.
These are container results, not results of a long-lived system.

---

## 1. A queue with a single reader still needs the writers' protection (2-CPU stress test)

### Rule (maintainer's wording, 2026-10-26)

A queue with only one reader still needs the lock the writers use. The race exists
on one CPU too (an interruption between two instructions); it is only rarer.

Status of the rule: the mechanism is **measured on 2 CPUs**. That it also happens on
one CPU is reasoning from the instruction sequence; it was never run on one CPU.

### What was found

UFSD keeps client requests in a queue anchored in CSA (`req_head`, `req_tail`,
`req_lock`). Clients append under `req_lock`. The server, the only consumer, took
the first element and cleared `req_tail` **without** `req_lock` (code comment:
"sole consumer; no CS lock is needed"). Interleaving that loses a request:

1. Queue holds one element A (`head = tail = A`).
2. Server: `req_head = A->next` (NULL). A is now the server's.
3. Client, between the server's two stores: sees a non-empty queue (`tail != NULL`),
   so it does **not** post the server; sets `A->next = B`, `req_tail = B`.
4. Server: `req_tail = NULL`. `req_head` is NULL; B hangs behind a block the server
   already handled. Nobody ever finds B. The client waits forever.

### Measurement that showed it

Setup: MVS/CE container with **2 CPUs**, two batch clients running at the same time
(a third started only after one had ended), each client with its own file, 6000 bytes
of payload (two 4K chunks) carrying client id, round, length, a pattern and a checksum.
Per round: 16 STAT, open/write/close, open/read/close, compare, remove. Counters per
client: `foreign` (another client's data), `corrupt` (content or checksum wrong),
`ioerr`. Before each run UFSD was stopped, the modules of the version under test
(UFSD, UFSDSSIR, UFSDCLNP together) were deployed, UFSD restarted: counters start at 0.

| Run | Version | Duration | Result |
|---|---|---|---|
| baseline-30 | main before both fixes | 1800 s planned | client 1 finished (11,276 rounds, 281,900 calls, 0/0/0); client 2 hung after 1–2 min in REMOVE, cancelled (S122) |
| main1 | main before both fixes | 300 s | one client finished (1,849 rounds, 0/0/0), the other hung in FREAD (S222) |
| branch1 | pool fix only | 300 s | one client finished, the other hung in STAT (S222) |
| branch2 | pool fix only | 300 s | both clients hung after 6,745 served requests (S222) |

All four runs hung. The hang is independent of the pool (ABA) fix.

State of the server's memory at the hang (container memory read):
- the waiting client sat in `ecb_timed_wait` (dump: `UFS#REM -> IEFSSREQ -> UFSDSSIR -> ecb_timed_wait`);
- its request block was neither in the queue nor in the free pool;
- three runs: `req_head = req_tail = 0` with an orphaned block; branch2:
  `req_head = 0`, `req_tail` pointing at the second client's block, the first
  client's block linked to it — both chained where the server never looks;
- pool chain intact, `req_lock = 0`.

`F UFSD,STATS` after the hang: `IN FLIGHT` stayed at 1 or 2 (was 0 before), `ERRORS 0`.

### Cause: confirmed by a replay, not by a dump

A host test replaying the interleaving (`TSTUFSRQ`) is red against the old logic
(`15 pass / 3 fail` at commit c007cb8) and green after the fix. The four memory
states above are all consistent with the interleaving. No dump shows the store
sequence itself.

### Fix chosen, and why it is not "take the lock in the dequeue"

The first idea was to take `req_lock` in `ufsd_dequeue` as well. The engineer
rejected a spin lock in the server: on one CPU a client interrupted while holding
the lock makes the server spin forever in its place. Instead: lock-free
multi-producer / single-consumer list. Clients push with CS on `req_head` (push
only, so no ABA); the server takes the whole chain with one CS (`head -> NULL`)
and reverses it into a list only it owns (`req_tail` field became `req_ready`;
anchor offsets unchanged). Only the push onto an empty chain posts the server.
Residual weakness (not a regression, noted by review): if that client dies between
its push and the cross-memory POST, requests pushed behind it wait until the next
push onto an empty chain.

### Measurement after the fix

Same setup, 2 CPUs, 2 clients, 6000-byte payload, 16 STAT per round, both fixes in:
- 1800 s: both clients finished, `foreign=0 corrupt=0 ioerr=0`, 713,804 requests,
  `ERRORS 0`, `IN FLIGHT 0`, pools back at 32/32 (requests) and 16/16 (buffers).
- 300 s on the final PR head `de4a52c`: 0/0/0, 100,004 requests, `IN FLIGHT 0`.

### Side finding: the queue hang had masked the pool (ABA) bug

A 1800 s run with the queue fix but **without** the pool fix (old main) showed
`foreign` 34 / 27, `corrupt` 5 / 6, `ERRORS 1076`. With both fixes: 0. The
earlier hangs ended every run within minutes, before this showed. Cause of the
foreign/corrupt data not confirmed in a dump; the pool fix (CDS on {head, tag})
makes it go away. This was also the first run to execute the CDS instruction and
multi-CPU behaviour on MVS; before it, the pool fix was proven only by a host test
with a stand-in for CDS and by a listing check (`CDS 6,2,0(4)`, even/odd register pair).

Not covered: more than 2 CPUs, runs longer than 30 min, a long-lived system,
`mbt test --mvs` under load.

---

## 2. Start from an APF-authorized library on TK5: IEAAPF00 and an IPL, no dynamic APF

Container: TK5 Update 5 with UFSD 1.5.1 SMP-installed (APPLY RC 04 only because
`HMA2461 SYSMOD TUFS150 NOT FOUND`, the expected result of the upgrade).

- `D PROG,APF` is not valid on 3.8j (observed). The maintainer's rule: there is no
  dynamic APF on TK5; a library becomes authorized through `SYS1.PARMLIB(IEAAPF00)`
  and an IPL. (Dynamic adding was not tried separately in this run.)
- Change made (container only): one entry appended; the previous last entry gets a
  trailing comma, the new last entry has none:

```
$ diff apf.orig apf.new
5c5,6
<  EXH.ESPLIB TK5002                                                      00000517
---
>  EXH.ESPLIB TK5002,
>  UFSD.LINKLIB TSO001                                                    00000617
```

- Controlled re-IPL in the container: `/F BSPPILOT,SHUTNOW`, `/$PJES2`, `/Z EOD`,
  `/QUIESCE`, then the container's IPL script. Not the container's shutdown script
  (it ends the container).

Evidence that the library was authorized — the same module before and after:

```
before (UFSD.LINKLIB not in IEAAPF00):
UFSD007I AUTHORIZED BY SVC (MODULE KEY 8)
after:
UFSD007I AUTHORIZED BY LIBRARY (MODULE KEY 0)
UFSD001I UFSD 1.5.1 READY -- 3 DISKS, 78K CSA, 64 SESSIONS, 256 FILES
```

Why it matters: an AC(1) module fetched from an APF library lands in subpool 252
key 0 while the started task runs key 8, so a store into a writable static abends
S0C4 (the reason for UFSD's "no writable statics in AC(1) modules" rule). Without
the APF entry the program authorizes itself by SVC and stays key 8; the key-0
path is not exercised. 1.5.0 had not been tested from an APF library; 1.5.1 was
(release candidate, JOB 53 for the tests): clean start, 6 MVS test programs,
446 assertions in batch and TSO, 0 failures, clean `P UFSD` (`UFSD099I SHUTDOWN
COMPLETE`) and a clean restart under key 0. Server counters afterwards: 244
requests, 4 errors (not traced one by one; they fit the deliberate negative cases
of the integration test), `IN FLIGHT 0`, pools 32/32 and 16/16.

Related: conflict CF-2026-001 (AC(1) versus self-authorization).

---

## 3. Load-module size from the PDS directory (PDS2STOR), and what it is checked against

How the "size" in the release tables was read: from the PDS directory entry of the
load module, **3 bytes at offset 10 of the entry's user data** (PDS2STOR, the
module's storage requirement), taken from `load.xmit`. IEHLIST shows the user data
in 5-byte groups; the field is the first 3 bytes of the third group.

Worked example, installed members of `UFSD.LINKLIB` (IEHLIST, third group, first 3 bytes):

| Member | Hex | Bytes |
|---|---|---:|
| UFSD | 0258E0 | 153,824 |
| UFSDSSIR | 006E50 | 28,240 |
| UFSDCLNP | 00A960 | 43,360 |
| UFSFMT | 01B740 | 112,448 |

Check of the method: the same script applied to the 1.5.0 `load.xmit` gave exactly
the numbers on the published 1.5.0 release page, and the IEHLIST bytes of the
installed members equal the numbers read from the XMIT.

Caveats:
- The directory value is a storage requirement, not the data set or file size.
- Sizes depend on the build: this candidate was built locally with LIBC/370 2.25.1,
  the release build in CI is pinned to 2.24.1 (`UFSD005I` shows the library version
  linked in: `LIBC370 2.24.1 (EF09210)` in 1.5.0, `LIBC370 2.25.1 (FCDE4E8)` in the
  candidate). Candidate numbers are therefore not release numbers; sizes for a
  release page are read from the published `load.xmit`.
- `mbt package` writes no `SHA256SUMS`; hashes of a local build are not those of the
  release build.
