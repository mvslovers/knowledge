# SVC 99: no volume has room for a new temporary data set, and without S99NOMNT the task waits on IEF238D

Measured 2026-12-26/27 on MVS 3.8j, **only in throwaway MVS/CE containers with two CPUs**. Not run on
TK5, on a real stand or on a system with one CPU. Found while fixing mvslovers/httplua#49. It may
concern any server that allocates new data sets dynamically (SVC 99); only HTTPLUA was measured.

## Finding

A new temporary data set is requested and no volume has room for its primary quantity:

- **Without `S99NOMNT`** SVC 99 does not return an error. MVS asks the operator
  (`IEF238D ... REPLY DEVICE NAME OR 'CANCEL'`) and the program waits for the reply. After `CANCEL`,
  SVC 99 returned error `0484`.
- **With `S99NOMNT`** SVC 99 returned at once with error `0218`, info `0000`. No operator message.

`S99NOMNT` is `X'20'` in the first flag byte of the SVC 99 request block (`ibm/mvs/iefzb4d0.h` of
libc370: "do not mount volumes").

## The request

HTTPLUA `alloc_temp()`: verb `S99VRBAL`; text units for returned ddname, `DALDSNAM` = `&name`, new data
set, `SPACE=(CYL,(15,15))`, block size 27998, LRECL 255, VB, PS. **No unit and no volume.**
`flag1 = S99NOCNV`, with the fix `S99NOCNV | S99NOMNT`.

## Measured

HTTPD with HTTPLUA, one script request allocating `&STDOUT` and then `&STDERR`. UFSD 2.0.0-rc1. To force
the shortage, every PUBLIC and STORAGE volume of the MVS/CE image was filled with data sets until fewer
than 15 cylinders were empty. No test switch in the module.

Run 1, during the fix (HTTPD `3f5bf5f`):

| HTTPLUA | Space | Result |
|---|---|---|
| `662e125`, no `S99NOMNT` | volumes full | `IEF238D HTTPLT - REPLY DEVICE NAME OR 'CANCEL'`, no answer to the client. After `CANCEL`: HTTP 500, `HTTPD502E ... error=0484`. Number of requests not recorded. |
| `c02c944`, with `S99NOMNT` | volumes full | 27 of 27 requests HTTP 500 in about 0.2 s, one message each, no `IEF238D` |
| `c02c944` | room for exactly one data set (20 empty cylinders on one volume) | 5 of 5 HTTP 500, `STDERR not allocated`; `STDOUT` succeeded each time |
| `c02c944` | space freed again | the same server process answered 200 of 200 |

Run 2, independent acceptance test, `S99NOMNT` only (HTTPD `93baddc`, HTTPLUA `c02c944` built with cc370
1.4.0 and libc370 2.6.1):

| Space | Result |
|---|---|
| volumes full | 25 of 25 requests HTTP 500, exactly 25 messages, no `IEF238D`, no operator reply pending |
| room for exactly one data set | 6 of 6 HTTP 500, `STDERR not allocated`, error `0218` |
| space freed again | the same server process answered 60 of 60 correctly, no further message |

The console message with the volumes full:

```
HTTPD502E HTTPLUA: STDOUT not allocated, SVC 99 error=0218 info=0000
```

## Read from source, not measured

libc370 (commit `d7823a6f`) sets `S99NOMNT` in `__dsalc()`, `fopen()`'s create path and `dynalloc()`
only when the request names a unit or a volume (the first two also leave it off when a mount is asked
for). A caller of these functions that names neither therefore sends a request without the flag.
Whether it then waits on `IEF238D` when space is short was not run.

## Sources

- The fix and the acceptance test of mvslovers/httplua#49: the measurements of both runs.
- mvslovers/httplua#49, and its pull request with the fix:
  https://github.com/mvslovers/httplua/pull/57 (commit `c02c944`, merged as `ae40a7d`).
- No job numbers are recorded in either place.

## Not measured

- TK5, a real stand, one CPU.
- Other space requests than `(CYL,(15,15))`, a request that names a unit or volume, an existing or
  permanent data set, a shortage that only hits the secondary extent while writing.
- That further allocations of the same server queue behind the waiting one. The commit message and the
  code comment of `c02c944` say so; no figures are recorded for it.
- Whether `S99NOMNT` also avoids the `IEF238D` seen when every volume already holds a data set of the same
  name (see the inbox note of 2026-12-26 on temporary data set names).
- The meaning of `0218` and `0484` was not checked against a manual here.
