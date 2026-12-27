# VM/370 R6 (VM/370 CE V1R1.2) and ECPS:VM: the virtual interval timer assist, EVMA's exits, and three traps for an emulator

Date: 2026-11-15. Platform: **VM/370 Release 6 with IBM's PLC, as built in
VM/370 Community Edition V1R1.2** (UP, &VIRREAL 1). Not MVS.

## Sources

- Ferrite issues mvslovers/ferrite #36 (VM assist), #37 (CP assist), #38 (EVMA,
  timer assist). The facts are in #38's comment "From CP's code, part 1"
  (2026-11-14) and in the decisions in #38's body.
- SY20-0886-1 (VM/370 System Logic and Problem Determination, Vol. 1),
  Appendix A, pp. 1-409 to 1-422.
- CE's CP: assembler listings made on a scratch copy of the packs (VMFASM ...
  DISK). Offsets below are listing LOCs within the module. They are kept
  outside any repository.
- The measurements were run on Ferrite main 2c1f483 to
  9e5ca21, and on Hercules (SDL 4.x) with `ECPSVM YES`.

## Facts with measurements

1. **The real interrupt for an expired virtual interval timer is external code
   X'0100', not X'0080'.**
   - *Manual:* SY20-0886-1, p. 1-421. If the assist cannot present the
     expiry to the virtual machine, it presents it to the real machine with
     halfword code bit 7 on and bits 0-6 off.
   - *Listing:* CP's external FLIH DMKPSA tests the high byte of the code for
     X'01' and goes to DMKDSPE. DMKDSPE queues an XINTBLOK with code X'0080',
     mask X'0080' and sort value 0 for the guest.
   - *Measured:* on CE as shipped, CP DCP of DMKDSPEC/DMKDSPIT
     (X'031AB8'/X'031ABC', from 094's CPLOAD MAP). With the timer assist,
     both counters rise with CMS BLIP: +4/+5 over about 8.6 s of virtual
     time, 4 blips. With SET ASSIST NOTMR, DMKDSPEC stays +0. With the VM
     assist alone, DMKDSPEC stays 0.

2. **CP assumes the timer assist whenever the CP assist is available.**
   - *Listing:* DMKLOG X'934'-X'95E' sets VMMCR6 X'01' (timer assist) only
     when CPSTAT2 shows the CP assist available.
   - DMKDSP's fast path (X'CC') and RUNTIME (X'20C') skip CP's own update of
     virtual X'50' when VMMCR6 X'81' (VM assist plus timer assist) is set.
   - *Measured:* an emulator that offers the CP assist without the timer
     assist leaves every guest's interval timer standing. On Ferrite before
     #40, CMS BLIP produced no blips.

3. **Hercules is no oracle for the timer assist.**
   - *Measured:* with `ECPSVM YES`, CMS BLIP produced 0 blips while the timer
     assist was on. Only SET ASSIST NOTMR gave blips (0.485 per virtual
     second). Location X'50' fell by about the total time and then went up
     again.
   - In the 1 MiB page-0 test, CP's MICVTMR moves were the same as on
     Ferrite; the timer values differed.

4. **At logon, DMKLOG sets MICVTMR to AVMREAL for every user that is not
   V=R.** That is 0 on CE, or the V=R guest's VMBLOK address if one is logged
   on.
   - *Listing:* DMKLOG X'95A', R6 base code from VA07315. The correct
     pointer, guest page 0 + X'50' or VMBLOK+X'6C' (VMTIMER), is set only
     later, by DMKPTR, DMKRPA, DMKMCH or SET ASSIST TMR.
   - Real word 0 is CP's restart new PSW. VMBLOK+0 is VMQFPNT.
   - *Measured:* a Ferrite diagnostic over the CMS and autolog workloads saw
     the assist's target as guest X'50' through MICRSEG 262,138 times and
     VMTIMER 6 times, and never any other word. So the window was not reached
     there.
   - Ferrite decrements only a legitimate target (#38, decision 3).

5. **MICVTMR follows page 0.**
   - *Listing:* when page 0 is stolen (DMKPTR X'BBC'-X'BF0', X'F5E'-X'F92';
     DMKRPA X'C8'), CP saves guest X'50' into VMTIMER and points MICVTMR at
     VMBLOK+X'6C'. When page 0 comes back (DMKPTR X'3A6'-X'3D6',
     X'472'-X'49C'), CP restores X'50' from VMTIMER and points MICVTMR at the
     frame + X'50'. Both only with VMTLEVEL X'C0', VMMCR6 X'01' and a MICBLOK.
   - *Measured* (real storage 1 MiB and 2 MiB, a user idle while another one
     assembles):
     - MICVTMR = VMBLOK+X'6C' while page 0 was out;
     - VMTIMER unchanged while the user idled;
     - every page-in restored VMTIMER exactly (8 of 8);
     - the assist decremented VMTIMER for users that ran with page 0 out
       (at least 400 times).

6. **CP's own code after EVMA's SIO/SIOF exits reloads the guest PSW from
   PROPSW (X'28').**
   - *Listing:* after DMKVSIVS and DMKVSIEX, CP's I/O simulation leaves
     through DMKVSJ VIOEXIT/VIOEXITX/VIOEXITY → VIONWAIT → FASTDSP →
     DMKDSPA. DMKDSPA's fast path tests PROPSW+1 (X'98') and restarts from
     PROPSW (X'104').
   - So a partial EVMA instruction must leave PROPSW and X'8C'-X'8F' as the
     privileged-operation interruption would: the old PSW pointing to the
     next instruction, ILC 2, code 2.
   - *Measured:* without that, MVS/CE's IPL under VM/370 CE failed with
     DMKVMI022E and a disabled wait. With it (#38, decision 21), MVS/CE ran
     with all of EVMA to the TSO logon and LOGOFF.
   - The other partial exits (DMKDSPB, DMKDSPCH, DMKTMRCC/SP) do not read
     PROPSW.
   - An earlier reading had called X'28' dead after
     every exit. That was wrong.

7. **DMKVMI022E "VADDR MISSING OR INVALID" is not an SIO error.**
   - *Source:* DMKVMI, the IPL simulator, runs in the guest. It issues 022E
     only at BADEVICE: after DIAG X'24' for the IPL device, when the class is
     not DASD, tape, CTCA or reader, or when the DIAG gives cc 3 and leaves a
     stale R1.
   - This happens before DMKVMI's first SIO. SIO and TIO errors are 230E and
     231E.

## Already known, for reference

- CE's free trap HRC035DK (`&FRETRAP SETB 1`) no-ops DSP1, DSP2, UNTFR,
  FREEX and FRETX at IPL (DMKCPI977I).
- Hercules' ECPS:VM detects the trap and still runs DSP1/DSP2.
  `ECPSVM YES NOTRAP` keeps CE's no-ops (Bob Polmanter, s390guy/vm370#189,
  2026-11-13).
- A trap-free CP build: ferrite-media `cpc/vmce-notrap`.
- 094's CPNUC MAP on the shipped CE packs is a stale 2021 map. CPLOAD MAP
  (2022) matches the shipped nucleus.
