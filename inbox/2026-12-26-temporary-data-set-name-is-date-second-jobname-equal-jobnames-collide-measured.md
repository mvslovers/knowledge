# A temporary data set name is made of date, second and job name: equal job names collide

Measured 2026-12-26 on MVS 3.8j, **only in a throwaway MVS/CE container with two CPUs**. Not run on
TK5 or on any other system. Found while diagnosing mvslovers/httplua#49. It concerns every program
that allocates temporary data sets dynamically (SVC 99), not only HTTPLUA.

## Findings

**1. The name.** A dynamic allocation with `DALDSNAM` = `&name` and `DISP=NEW` gets the data set name
`SYSyyddd.Thhmmss.RA000.<jobname>.<name>`. Without `DALDSNAM` the name ends in `...RA000.<jobname>.R<nnnnnnn>`.
Names returned by `DALRTDSN`:

```
SVC99 OK STDOUT    dsn=SYS26360.T162645.RA000.HTTPLT.STDOUT      server A
SVC99 FAIL STDOUT  rc=4 error=0210 info=0000                     server B, same second
SVC99 OK STDOUT    dsn=SYS26360.T171708.RA000.HTTPLT.R0000165    no DALDSNAM
```

**2. Two address spaces with the same job name collide.** When both allocate the same `&name` in the
same second, both ask for the same data set name and the second is refused with SVC 99 return code 4,
error `0210`. Leaving the name out does not avoid it: four servers with one job name still failed
36 of 100 times with `0210`. The `R<nnnnnnn>` number therefore is not unique across address spaces
(it looks like a counter per address space).

The first request does not have to be still running. Requests to server A alone: none failed. With one
request to server B, answered before the request to A is sent, 12 of 20 requests to A got no answer
(error code not recorded in that run).

**3. Inside one job the same name is accepted, but only once per volume.** A second allocation of the
same name on the same volume fails with error `4704`. Without a volume in the request, each further
allocation went to another volume and each data set read back its own content. The system used 16
volumes; the 17th allocation asked the operator (`IEF238D ... REPLY DEVICE NAME OR 'CANCEL'`) and
waited, and after `CANCEL` returned error `0484`.

## Measured

Web servers started from one procedure, each request allocating `&STDOUT` and `&STDERR`, a new
connection per request. HTTPD `63db0c3` (4.7.0-dev), HTTPLUA `5b7283e`, UFSD 2.0.0-rc1.

| HTTPLUA | Servers | Job names | Requests | No answer |
|---|---|---|---|---|
| unchanged | 4 | same | 100 | 44 |
| unchanged | 4 | four different | 100 | 0 |
| with diagnostic messages | 4 | same | 80 | 38 (38 times `0210`) |
| with diagnostic messages | 4 | four different | 200 | 0 |
| test: `&name` carries the ASID | 4 | same | 200 | 0 |
| test: no `DALDSNAM` | 4 | same | 100 | 36 (36 times `0210`) |

Two servers with the same job name:

| Requests | Failed |
|---|---|
| to server A only, 200 one after the other | 0 |
| to server A only, 120 with six in parallel | 0 |
| one to server B right before each one to A | 12 of 20 |

One server alone: up to 8 allocations of one name within a second were accepted, and every response
had its own content. No failure was seen under HTTPD with one server.

## The test program (same job, same name)

A batch job calling `__svc99()` (libc370) with: ddname returned, `DALDSNAM` `&STDOUT`, new data set,
block size 27998, LRECL 255, VB, PS, space 1,1 tracks, `DALRTDSN` (`X'0056'`) and `DALRTVOL`
(`X'005D'`), verb `S99VRBAL`, `flag1 = S99NOCNV`.

| Case | Result |
|---|---|
| 2 allocations naming the same volume | first ok, second error `4704` |
| no volume, repeated while none is freed | one each on 16 different volumes, each reads its own line |
| the 17th at the same time | `IEF238D`, waits; after `CANCEL` error `0484` |

The program compared the content of each data set with what it had written to it.

## Sources

- mvslovers/httplua#49, the comment with the cause:
  https://github.com/mvslovers/httplua/issues/49#issuecomment-8104910867
- Job and console output of the runs above, from the diagnosis of that issue. The test program and the
  test build are not in a repository.

## Not measured

- TK5, a real stand, or a system with one CPU.
- Whether the `.RA000` qualifier can take another value.
- A name that is unique per request. Only the per address space variant (ASID in the name) was run.
- Another job (batch) with the same job name as a server.
- The C library's `tmpnam()` names (`&&TMP00001`).
- One server with fewer volumes for temporary data sets than concurrent requests.
- The meaning of `0210`, `4704` and `0484` was not checked against a manual here.
