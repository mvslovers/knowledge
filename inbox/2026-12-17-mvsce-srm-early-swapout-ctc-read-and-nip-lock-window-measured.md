# MVS/CE 4.1.2: an early unilateral swap-out holds a job with an open CTC READ; a NIP local-lock window (measured)

Source: Ferrite issue mvslovers/ferrite#68 (closed for case A 2026-12-16), with the hunt files in ferrite-media `cpc/mvsce/tools/nsf370/hunt68/` (swap/, cmp/, mpl/, rq/; latest 8a6e19f). Measured with Ferrite's ring recorder (FERRITE_SIGNAL_RING, FERRITE_SIGNAL_RING_WHEN, ef15402) on 1 and 2 CPUs; cross-checked on Hercules 4.9.1 as a black box.

## A. SRM swaps a batch job out before its first MPL adjustment (MVS behaviour, not the emulator's)

- MVS/CE 4.1.2's IPS puts batch and HTTPD (the mvsMF STC) in domain 1 with CNSTR=(1,50,1); the target MPL starts at its minimum, 1.
- The SRM's first target-MPL adjustment comes at SRM clock about 30000 (about 30 s after IPL). Before it, with two in-storage members over a target of 1, the one-second swap analysis swaps a job out unilaterally: reason X'0A', stored at 06E734.
- The swap-out stays in transit while I/O is active: MVS lets active I/O end. A CTC READ that only ends when data arrives (nsf370 TSTHIO's drain READ on a CTCI pair) therefore holds the space quiesced. Signs: the TCB has a STATUS stop reason (TCB+X'20' = 0001), so POST does not make it ready in the ASCB; the STOP loop set not-dispatchable on the tasks and the START loop reset only one.
- When data arrives the READ ends, the swap-out completes (06E2BC, 06E31A), the space comes back at once and the status bits are reset (03C560).
- Timing over 42 runs: jobs started 33-35 s after the emulator's start hung; all started at 39 s or later passed. Same on 1 and 2 CPUs. Hercules shows the same long-wait swap-out and reaches the job later.
- MIH later reports the open READ (IGF991I, "device and channel end pending").
- Remedies are on the workload side: keep the space non-swappable during such I/O, start after SRM's first adjustment, or an IPS with domain 1's minimum MPL at 2 (or HTTPD in its own domain). The last also removes 20-26 s stalls of early batch steps.

## B. A NIP stall window at the local-lock release (MVS design window)

- At NIP and right after it, both CPUs can wait while work is ready; any outside interruption restarts them.
- Cause as decoded: the local-lock release at 00DB5A/00DC46 schedules an SSRB that may run only on CPU 0 onto the LSMQ without a rescan. Host-side pauses of an emulator's CPU threads open the window; it is an MVS design window, not a misexecution.
- Status: understood, not fixed; a spin test was parked.
