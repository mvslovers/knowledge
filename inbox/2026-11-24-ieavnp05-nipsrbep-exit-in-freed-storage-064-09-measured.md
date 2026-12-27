# IEAVNP05: the SRB NIPSRBEP runs its last instructions in storage the posted NIP task frees and overwrites (wait state 064-09 on a two-CPU IPL)

Raw capture, 2026-11-24. Measured on Ferrite (S/370 emulator, ferrite issue #19), MVS/CE, two CPUs.

## Symptom

Rarely, on an IPL with two CPUs, CPU 1 ends in disabled wait PSW `00020000 80090064` shortly after the reply to IEA101A. It executed X'0000' at X'0001B4' of its prefix page.

- Wait state 064 (GC38-1008-3, VS2 Release 3.7 System Codes, p. 62): NIP trapped an entry to RTM. Bits 32-47 give the reason, and 09 is a program check. The wait state is the consequence, not the cause.
- X'1B4' is not code. It is the R13 slot of FLCGRSAV (X'180'-X'1BF', IHAPSA). The branch that got there is `BNE X'173'(,12)` with R12 = X'41' (X'41' + X'173' = X'1B4'). That instruction belongs to the next NIP module, which now sits where the SRB's last instructions were.

## The routine (source)

The source is the reconstruction in `IEAVNP05.ASM` of the project mvs38src (NIP memory initialization), PL/S statements 1230-1276, about lines 11352-11520.

- **NP5WTPAG**, "WAIT FOR PGOUT TO COMPLTE", is called after each page-out of X'18000' bytes of loaded modules and at the end.
  - It GETMAINs an SRB plus an extension in SP245, with SRBASCB set to the master's ASCB and SRBEP to NIPSRBEP.
  - Loop at NP5RESCH: clear XECBXMP; STM the registers into the extension; `SCHEDULE SRB=(1),SCOPE=LOCAL`; `WAIT ECB=XECBXMP`; then `CLC ASMIORQR,ASMIORQC` (ASMVT: page I/O requests against completions).
  - If they differ, the loop goes round again. If they are equal, it FREEMAINs the SRB area and returns ("CONTINUE LOADING").
- **NIPSRBEP**, "SRB TO ALLOW ASM TO CONTINUE PAGE I/O WHILE NIP05 TESTS ASMVT FOR COMPLETION", runs these steps in order:
  1. `SETLOCK OBTAIN,TYPE=LOCAL` (through PSALITA)
  2. LM the NIP05 registers back
  3. `L RENTRY,CVT0PT01`, then BALR to the branch entry of POST, as an XMPOST (sign bit on in the ECB address, ERRET NP5XMPER)
  4. `SETLOCK RELEASE,TYPE=LOCAL`
  5. restore R14 from XSAVE14 and BR R14

The trap's capture shows the same shape: lock manager, POST by CVT0PT01, lock manager, then three instructions (`LR 12,10; LR 14,5; BR 14`) back to the dispatcher. In the reconstruction the last instructions read `L REXIT,XSAVE14; BR REXIT`, so the load module's exit sequence differs from the reconstruction in detail.

## The window

1. The XMPOST runs while the SRB holds the master's LOCAL lock, so the NIP task is not yet dispatchable.
2. The SETLOCK RELEASE makes the task dispatchable. That is where the SIGP (external call) to the other CPU comes from.
3. After the release, the SRB still has its last instructions to execute, and they are in IEAVNP05's own storage.
4. On the other CPU, the posted task finds ASMIORQR = ASMIORQC, FREEMAINs the SRB, and returns. IEAVNP05 ends, and NIP brings the next module in over IEAVNP05's storage.

On real hardware this race is three instructions against thousands. It opens only when something holds the CPU that runs the SRB between the release and its BR, for example an emulator whose CPU thread the host deschedules.

## Measurements (Ferrite, event log on the CPU rings)

- **Rounds per IPL:** in 1,190 passing IPLs, every run has 108 rounds of the routine before the reply to IEA101A, then 192 rounds after it, about 86 µs apart.
  - The first write over the routine's line comes about 1 ms after the reply's interruption.
  - The rounds after it are at the same address with the same shape, so the module is in place again, or another one has the routine at the same offset. This is not resolved. Neither is where IEA101A falls in the RIM order relative to IEAVNP05.
- **The trap's run:**
  - CPU 1 had a round after the reply, 37 instructions short of its end, and its thread got no host CPU for 5.07 ms.
  - CPU 0 took the external call, ran 22 more rounds itself, ended the module, and issued SVC 8 with four SIOs to the next one.
  - The write over the line is an instruction of CPU 0 (at X'0579A6'), about 60,000 instructions after the external call.
- **Head start, from the 905 runs where one CPU had the last round and did the write itself:** from the call at X'1EA26E' to the write, at least 10,250 instructions, median 21,965.
- **Rates:**
  - Under load (eight IPLs at a time on four processors): about 1 trap in 1,000 to 1,300 IPLs.
  - Serially on an idle cloud host: 1 in 950.
  - Hercules 4.9.1: none in 1,918 IPLs.
- **Deterministic reproduction (hold test, ferrite branch cloud/lag-bound):** a hook holds CPU 1's thread when it begins a run at X'1EA270' in a round after the 150th.
  - Without a bound on the threads' lead: 4 of 4 IPLs trap on the Mac (M2 Pro), 12 of 12 on the cloud host.
  - With a bound (a CPU waits when it is 4,096 instructions ahead, looking every 1,024, at most 20 ms): 10 ms holds pass, 4 of 4 on the Mac and 8 of 8 in the cloud. 30 ms holds trap again at the 20 ms limit.

Sources:
- ferrite-media commits c54c095, 08f42a2 and 2fb5874 (cpc/mvsce/tools/race/nip/README.md, ring patch, ring_summary.py, ring_head.py)
- ferrite issue #19
