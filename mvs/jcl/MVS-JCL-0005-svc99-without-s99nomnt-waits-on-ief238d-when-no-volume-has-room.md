---
id: MVS-JCL-0005
title: When no volume has room, SVC 99 for a new temporary data set waits on IEF238D — with S99NOMNT it returns error 0218 at once
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/httplua#49 and PR #57 (commit c02c944, merged as ae40a7d): forced shortage, throwaway MVS/CE container with 2 CPUs; no job numbers recorded"
  - "The acceptance run (25 of 25, 6 of 6, 60 of 60) is from the inbox note"
  - "libc370 d7823a6f: src/dynit/dynalloc.c, src/mvs/dynalloc/@@dsalc.c, src/stdio/@@fpnew.c (when S99NOMNT is set); include/ibm/mvs/iefzb4d0.h (S99NOMNT X'20')"
verified_on: 2026-12-27
applies_to: [httplua, httpd, libc370, ftpd, mvsmf]
tags: [svc99, dynalloc, s99nomnt, ief238d, 0218, 0484, space, allocation-recovery, operator-reply, server]
related: [MVS-JCL-0003, MVS-JCL-0004]
---

## The claims

A new temporary data set is requested and no volume has room for its primary quantity:

1. **Without `S99NOMNT`, SVC 99 does not return an error.** MVS asks the operator
   (`IEF238D ... REPLY DEVICE NAME OR 'CANCEL'`) and the program waits for the reply.
   After `CANCEL`, SVC 99 returns error `0484`. `[tested]`
2. **With `S99NOMNT`, SVC 99 returns at once with error `0218`, info `0000`**, and no
   operator message. `[tested]`

`S99NOMNT` is X'20' in the first flag byte of the SVC 99 request block ("do not mount
volumes"). A server that must not stop on an operator reply sets it.

## The request

Verb `S99VRBAL`; returned ddname, `DALDSNAM` = `&name`, new, `SPACE=(CYL,(15,15))`,
block size 27998, LRECL 255, VB, PS. **No unit and no volume.** `flag1 = S99NOCNV`,
with the fix `S99NOCNV | S99NOMNT`.

## Evidence

Every PUBLIC and STORAGE volume filled until fewer than 15 cylinders were empty; no
test switch in the module.

| Space | Without `S99NOMNT` | With `S99NOMNT` |
|---|---|---|
| volumes full | `IEF238D`, no answer to the client | 27 of 27 (second run 25 of 25) fail in about 0.2 s, one message each |
| room for exactly one data set | - | 5 of 5 (second run 6 of 6): first allocation succeeds, second fails |
| space freed again | - | the same server process answers 200 of 200 (second run 60 of 60) |

```
HTTPD502E HTTPLUA: STDOUT not allocated, SVC 99 error=0218 info=0000
```

## libc370 does not always set it

`__dsalc()`, the create path of `fopen()` and `dynalloc()` set `S99NOMNT` only when the
request names a unit or a volume (the first two also leave it off when a mount is asked
for). A caller that names neither sends a request without the flag. `[source: libc370
d7823a6f]` Whether such a call then waits on `IEF238D` when space is short was not run.
`[inferred]`

## Not measured

- TK5, a system with one CPU; other space requests; a request that names a unit or a
  volume; an existing or permanent data set; a shortage of the secondary extent while
  writing.
- That further allocations of the same server queue behind the waiting one (stated in
  the commit message of `c02c944`, no figures).
- Whether `S99NOMNT` also avoids the `IEF238D` of **MVS-JCL-0004**.
- The meaning of `0218` and `0484` against a manual.
