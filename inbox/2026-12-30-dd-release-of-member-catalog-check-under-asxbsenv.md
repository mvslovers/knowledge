# MVS 3.8j: releasing the DD of a PDS member opened for output makes a catalog access check against ASXBSENV

Measured 2026-12-29 on MVS/CE with RAKF; the message and its disappearance also measured on TK5 (RAKF 2.1.1) on 2026-12-30.

A started task allocates a cataloged PDS with SVC 99 (DSNAME and DISP=SHR, no volume) under a logged-in user's ACEE, writes a member and closes it. CLOSE issues no message. The unallocation of the DD does:

    RAKF000A  <stc user>,<group>,DATASET ,<pds>
    IEC331I 056-006,...,RCU ,IGG0CLBM

The check is made against whatever ASXBSENV holds at that moment, here the identity of the started task. The member is stored all the same.

It was seen only in a catalog marked RACF (YES), not in one marked RACF (NO); see MVS-VSAM-0002 for how catalogs get that mark.

| Variant | Message at unallocation |
|---|---|
| Member, DISP=SHR, new or existing | yes |
| Member, DISP=OLD | yes |
| Member, DISP=SHR with DALNDISP=KEEP | yes |
| Member, unallocation with DUNOVDSP=KEEP | yes |
| Member, allocated with VOL=SER and UNIT | no |
| Sequential data set, OLD or SHR | no |

Not determined: why catalog management is entered at unallocation. Not tested: RAKF 1.2.x.

Consequence: a program that switches ASXBSENV per user has to release such a DD under that user too, not only OPEN under it. Doing so removed the message on both systems.
