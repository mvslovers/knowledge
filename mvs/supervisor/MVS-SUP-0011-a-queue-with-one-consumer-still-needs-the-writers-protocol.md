---
id: MVS-SUP-0011
title: A queue with a single reader still needs the writers' protocol — an unlocked dequeue lost requests on two CPUs
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/ufsd#159 and PR mvslovers/ufsd#162 (merged 2026-10-23, c5713bd): cause, fix, host test TSTUFSRQ, stress runs on a throwaway MVS/CE container with 2 CPUs"
  - "ufsd v1.5.1 release notes (the four hung runs, the 30 minute and 5 minute runs after the fix); tag v1.5.1 contains c5713bd and a48ab1b"
  - "ufsd src/ufsd#rq.c at v1.5.1"
  - "The per-run table and the memory state at the hangs are from the inbox note of the runs"
verified_on: 2026-10-23
applies_to: [ufsd]
tags: [multiprocessor, 2-cpu, race, cs, lock-free, queue, csa, cross-address-space, ecb, post, wait]
related: [ECO-0004, MVS-SUP-0013]
---

## The rule

**A queue with only one reader still needs the lock or the atomic protocol the writers
use.** `[tested]` on two CPUs. That the same window exists on one CPU (an interruption
between two instructions, only rarer) is reasoning from the instruction sequence; it
was never run on one CPU. `[inferred]`

## The defect (UFSD up to 1.5.0)

UFSD queues client requests in CSA (`req_head`, `req_tail`, `req_lock`). Clients
appended under `req_lock`; the server, the only consumer, took the first element and
cleared `req_tail` without it.

1. The queue holds one element A (`head = tail = A`).
2. Server: `req_head = A->next` (NULL).
3. Client, between the server's two stores: sees a non-empty queue (`tail != NULL`),
   so it does **not** post the server; sets `A->next = B`, `req_tail = B`.
4. Server: `req_tail = NULL`. B hangs behind a block the server already took. Nobody
   finds it, and the client waits for ever.

## Evidence

Two batch clients on a 2-CPU container, 6000 bytes of payload per round:

| Run | Version | Result |
|---|---|---|
| baseline, 30 min planned | before both fixes | one client finished (281,900 calls), the other hung after 1-2 min |
| main1, 5 min | before both fixes | one client hung |
| branch1, 5 min | pool fix only | one client hung |
| branch2, 5 min | pool fix only | both clients hung |

At the hang the waiting client sat in its ECB wait, its request block was neither in
the queue nor in the free pool, and `req_lock` was 0. `F UFSD,STATS` showed
`IN FLIGHT` 1 or 2 with `ERRORS 0`.

The interleaving itself was not seen in a dump. It is confirmed by a host test that
replays it (red before the fix, green after) and by the fix removing the hang.

## The fix

Taking `req_lock` in the dequeue as well was rejected: it is a spin lock, and on one
CPU a client interrupted while holding it would leave the server spinning.
`[inferred]`

Instead (`ufsd#rq.c`, UFSD 1.5.1): lock-free multi-producer, single-consumer.

- Clients push onto `req_head` with `CS`. Push only, so no ABA.
- The server takes the whole chain with one `CS` (head → NULL) and reverses it into a
  list that only it touches.
- Only the push onto an **empty** chain posts the server. The server resets its ECB
  and looks at `req_head` again before it waits.

After the fix (with the pool fix), 30 minutes: 713,804 requests, no error, `IN FLIGHT 0`,
both pools full. A further 5 minutes on the final build: 100,004 requests. `[tested]`

One weakness remains, as before: a client that dies between its push onto an empty
chain and the POST leaves later pushes waiting until the next push onto an empty chain.
`[source: review of PR #162]`

## A hang can hide a second defect

The runs ended within minutes, before another race could show. A 30-minute run with the
queue fix but **without** the fix of the CSA pool pop (ABA, ufsd#142, now `CDS` on head
plus tag) produced foreign data in 34 and 27 reads, 5 and 6 corrupt reads and 1,076
server errors. With both fixes all were 0. `[tested]` That the pool race produced those
reads is an inference from code and runs; no dump shows two owners of one block.
`[inferred]`

A green host test with a stand-in for `CS`/`CDS` does not show that the S/370
instructions are right; the two-CPU run is what shows that.

## Not covered

More than two CPUs, runs longer than 30 minutes, a long-lived system.
