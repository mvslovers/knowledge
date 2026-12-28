---
id: MVS-SUP-0024
title: Before the SRM's first MPL adjustment a batch job can be swapped out, and the swap-out stays in transit while a READ is open — the job hangs until data arrives
status: tested
platform: [mvs38j]
sources:
  - "Inbox note 2026-12-17, part A: ring recorder on Ferrite, 1 and 2 CPUs; cross-check on Hercules 4.9.1 (black box)"
  - "Ferrite's internal tracker, as cited by the note"
verified_on: 2026-12-17
applies_to: [mvsce, nsf370]
tags: [srm, swap, swap-out, mpl, ips, domain, ctc, ctci, hang, status, quiesce, ipl, mvsce]
related: [MVS-SUP-0020]
---

## Symptom

A job that issues a CTC `READ` which only ends when data arrives hangs when it
starts soon after IPL. It passes when it starts later. It happens with one CPU
and with two, so it is not the two-CPU lost wakeup of `MVS-SUP-0020`, which it resembles. `[tested]`

## Mechanism (MVS/CE 4.1.2)

1. MVS/CE's IPS puts batch jobs and the HTTPD started task into domain 1 with
   `CNSTR=(1,50,1)`. The domain's target MPL starts at its minimum, 1.
2. The SRM's first target-MPL adjustment comes at SRM clock about 30000 (about
   30 s after IPL). `[tested]`
3. Before it, with two in-storage members over a target of 1, the SRM's
   one-second swap analysis swaps one out unilaterally (swap reason X'0A',
   stored at `06E734`). `[tested]`
4. The swap-out stays in transit, because MVS lets active I/O end. A `READ`
   that ends only when data arrives keeps the address space quiesced. `[tested]`
5. When data arrives the `READ` ends, the swap-out completes, the space comes
   back at once and the not-dispatchable bits are reset. `[tested]`

## How it looks in the storage of the hung job

- The task's `TCB`+X'20' is `0001` (a STATUS stop reason), so a POST does not
  make it ready in the ASCB. `[tested]`
- The MIH later reports the open READ (`IGF991I`, "device and channel end
  pending"). `[tested]`

## Timing

Over 42 runs, jobs that started 33 to 35 s after the emulator's start hung; all
that started at 39 s or later passed. Hercules shows the same long-wait swap-out and reaches the job later. `[tested]`

## Remedies (on the workload side)

Keep the address space non-swappable during such I/O; start the work after the
SRM's first adjustment; or use an IPS with domain 1's minimum MPL at 2, or
HTTPD in a domain of its own. `[assumed]` The note records no measurement of
them. The IPS change is also expected to remove 20 to 26 s stalls of early batch
steps. `[assumed]`
