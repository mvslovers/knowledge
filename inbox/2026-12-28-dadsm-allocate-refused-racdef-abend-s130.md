# DADSM Allocate: a RACDEF return code of 8 or 4 ends in abend S130 on TK5

Creating a new data set can end in abend S130 instead of a clean refusal.
DADSM Allocate (SVC 32) leaves through its common exit after the RACDEF and
releases a reserve it never took.

The common rule: on both systems measured, a new data set whose authority check
answers 8 or 4 is not created. They differ in how the create fails, with abend
S130 on TK5 and with an ordinary allocation error on MVS/CE. `[tested]`
That DADSM Allocate takes any RACDEF return code other than 0 as a failure, and
that its service level decides between abend and error, is concluded from these
runs and the disassembly below. `[inferred]`

Platform: MVS 3.8j. Measured on 2026-12-28 in disposable TK5 (Update 6) and
MVS/CE containers under Hercules, with RAKF. Not checked on any other system.

Each statement carries its basis: `[tested]` observed in a run, `[source]` read
in source or in a disassembly of the loaded module, `[inferred]` concluded.

## What happens on TK5, RACDEF return code 8

The request: an ordinary user (HERC03) creates a new data set under a qualifier
where that user has no ALTER authority.

- The allocation abends S130. The abending instruction is `SVC 13` in the
  nucleus ENQ/DEQ code, with R1 = `X'80130000'`. `[tested]`
- The DEQ that fails is issued by CSECT `IGG0325H` of load module `IGG0325A`,
  reached through SVC 99, allocation (`IEFAB4xx`) and SVC 32. Seen by walking the
  RB chain at an instruction break; the return address is `IGG0325H`+X'2BA',
  behind the `SVC 48` at +X'2B8'. `[tested]`
- Its parameter list names major `SYSVTOC`, minor the volume serial
  (`TSO002`). `[tested]`
- CSECT `IGG0325A` issues `SVC 133` (RACDEF, at +X'B4' and +X'EC') ahead of its
  ENQ/RESERVE `SVC 56` (at +X'182').
  `[source: AMASPZAP DUMPT of the load module, disassembled by hand]`
- An instruction trace shows RACDEF returning R15 = 8, `IGG0325A` setting
  `X'AC'` and leaving for the common exit (`IGG0325H`). The `SVC 56` is not
  executed on the way. `[tested]`
- That `SVC 56` is the reserve for the VTOC which the DEQ in `IGG0325H` expects.
  Its parameter list was not dumped. `[inferred]`

The code behind the RACDEF in `IGG0325A`, reassembled by hand `[source]`:

```
SVC   133               RACDEF
CH    R15,=H'4'
BL    (continue)        rc 0
BE    ...               rc 4:  LA R8,X'A8' (+X'2D6')  -> common exit
CH    R15,=H'8'
BE    ...               rc 8:  LA R8,X'AC' (+X'2DE')  -> common exit
```

A trap when reading storage here: in these DADSM modules the CSECT name string
sits at the **end** of its CSECT. Taking the last name in front of an address
names the preceding CSECT, `IGG0325G` instead of `IGG0325H` for the DEQ. The
description of the first pull request under Sources carries that mistake.
Use the CSECT map (`AMBLIST LISTLOAD`). `[tested]`

## Batch jobs are hit too

A job of HERC03, `EXEC PGM=IEFBR14` with `DISP=(NEW,CATLG)` on a refused data
set name (JOB00012 in the TK5 container), ended like this `[tested]`:

```
RAKF0005 INVALID ATTEMPT TO ACCESS RESOURCE
RAKF000A  HERC03  ,PROBEJ  ,DATASET ,HERC01.CURL.BATCH1
IEF197I SYSTEM ERROR DURING ALLOCATION
IEF272I PROBEJ S1 - STEP WAS NOT EXECUTED.
IEF453I PROBEJ - JOB FAILED - JCL ERROR
```

The job log shows no abend code. When the job was submitted again with an
instruction break on the `SVC 13` above, the break was reached with
R1 = `X'80130000'`. The address space at the break was not checked. `[tested]`

## RACDEF return code 4 (no profile covers the name)

With the `DATASET *` profiles in `SYS1.SECURE.CNTL(PROFILES)` replaced by one
generic profile per qualifier in use, and reloaded, creating a name that no profile covers also abends S130, for HERC03
and for the administrator HERC01. RAKF writes `RAKF0008` and `RAKF000B`. A name
under the user's own qualifier was created normally. `[tested]`

- Measured through SVC 99 only, not with a batch job. `[tested]`
- RAKF writes `RAKF000B` where it answers return code 4.
  `[source: RAKF ICHSFR00, label ENTYWARN]`
- Return code 4 therefore takes the `X'A8'` branch to the same common exit.
  That branch was not traced. `[inferred]`

A system whose profiles include `DATASET *`, as the shipped set does, has no
uncovered name.

## MVS/CE does not abend, but does not create either

Return code 8: the same kind of request on MVS/CE (user MVSCE02, a name under
`IBMUSER`, allocated through SVC 99, three attempts) produced
`RAKF0005`/`RAKF000A` and an ordinary allocation error, with no abend.
`[tested]`

Return code 4: with the profile set changed as above, a name that no profile
covers (RACHECK for it answered 4) was not created either, and nothing abended
`[tested]`:

- through SVC 99, for the administrator IBMUSER and for MVSCE02: the ordinary
  allocation error;
- in a batch job of IBMUSER, `EXEC PGM=IEFBR14` with `DISP=(NEW,CATLG)`:
  `RAKF000B`, then `IEF719I ... DATA SET PREVIOUSLY DEFINED`, and the step was
  not executed.

`IEF719I` misleads whoever looks for the cause: the name had not been used
before in that freshly started container. The `RAKF000B` lines ahead of the
message point to the profiles.

A name under the user's own qualifier was created normally without a profile.
`[tested]`

Not measured on MVS/CE: a batch job with return code 8.

The two systems carry DADSM at different service levels
(`AMBLIST LISTIDR`, `SYS1.LPALIB`, load module `IGG0325A`) `[tested]`:

| CSECT      | TK5     | MVS/CE  |
|------------|---------|---------|
| `IGG0325A` | UZ67577 | UZ51611 |
| `IGG0325H` | UZ63439 | RSI80040258 |

That the newer service level is the reason for the abend is a conclusion from
this difference. The MVS/CE modules were not disassembled or traced.
`[inferred]`

## What a program can do

Ask for ALTER authority on the new data set name, under the requesting user's
ACEE, before allocating, and **allocate on return code 0 only**. Report every
other answer as a refusal without calling allocation. A check that treats
return code 4 as permitted still runs into the failure above for every name no
profile covers. `[inferred]`

With such a check, refused creates on TK5 returned an ordinary error and did
not abend, for return code 8 and for return code 4 (20 in a row each).
`[tested]`

Requiring 0 refused no create that had worked before in the cases measured:
with return code 4 nothing was created on either system, through SVC 99 on both
and in a batch job on MVS/CE. `[tested]`

RAKF answers 0 without a profile in two cases that must keep working:

- names under the caller's own user ID `[source: RAKF ICHSFR00, ENTYCHCK]`;
  such a data set was created on TK5 and on MVS/CE with no profile covering it
  `[tested]`
- temporary data set names (`SYSnnnnn.Tnnnnnn.RAnnn...`)
  `[source: RAKF ICHSFR00, label ENTYTEMP]`; RACHECK for one answered 0 on
  MVS/CE `[tested]`

RACHECK, which such a check uses, and RACDEF, which DADSM issues, are answered
by the same RAKF routine, `ENTYCHCK`. `[source: RAKF ICHSFR00]`

## Sources

- <https://github.com/mvslovers/mvsmf/pull/655> (trace and the check before
  allocation)
- <https://github.com/mvslovers/mvsmf/issues/656> (the return code 4 case)
