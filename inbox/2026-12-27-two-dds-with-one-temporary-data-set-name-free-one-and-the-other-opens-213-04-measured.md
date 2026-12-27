# Two DDs with one temporary data set name: free one, and OPEN of the other fails with 213-04

Measured 2026-12-27 on MVS 3.8j, **only on MVS/CE (throwaway container, two CPUs), and only with
data sets on VIO**. Found while diagnosing mvslovers/httplua#58.

How MVS builds the name (date, second, job name, the name given), and why that makes names collide
between address spaces with the same job name, is in the note
`2026-12-26-temporary-data-set-name-is-date-second-jobname-equal-jobnames-collide-measured.md` and
is not repeated here. This note adds the case of two tasks in **one** address space.

## Finding

1. Two tasks of one job step each allocate `&&TMP00001` in the same second (SVC 99, `DISP=NEW`,
   VIO). Both get return code 0, and both get the **same** real data set name.
2. One task frees its DD.
3. The next `OPEN` of the other task's DD fails: `IEC143I 213-04,IFG0195G`, abend S213.

The allocation does not report the collision. The failure shows up later, in the task that did
nothing wrong.

## Trace (shortened)

`T195635.TMP` stands for `SYS26360.T195635.RA000.HTTPLT.TMP00001`; `t=` is the TCB address.

```
19.56.35 allocate t=9BA5B8 rc=0 dd=SYS00464 unit=VIO &&TMP00001 -> T195635.TMP    (A)
19.56.35 allocate t=9BAC18 rc=0 dd=SYS00466 unit=VIO &&TMP00001 -> T195635.TMP    (B, same name)
19.56.35 B opens its data set
19.56.35 B frees SYS00466, rc=0
19.56.35 A has opened its data set
19.56.35 allocate t=9BA8E8 rc=0 dd=SYS00467 unit=VIO -> T195635.TMP               (C)
19.56.36 C frees SYS00467, rc=0
19.56.36 A reopens to read
19.56.36 IEC143I 213-04,IFG0195G,HTTPLT,A,SYS00464,VIO
19.56.36 ABEND S213 TCB=009BA5B8
```

In all 9 S213 abends of the traced run another task had freed a DD with the same data set name before
the failing `OPEN`: 4 failed at the first `OPEN`, 5 at the reopen.

## Measured

A web server request per task, each with its own C run-time environment, 200 requests, 12 in
parallel. The names came from `tmpnam()` of LIBC/370 2.6.1, whose counter starts again in every
environment.

| What each request did | Result |
|---|---|
| `tmpfile()` | 6 S213 |
| `tmpnam()` and `fopen()` | 9 S213 |
| test: name unique per task and call | 400 of 400 correct on one server, 200 of 200 on four servers (24 in parallel) |

## Fix in LIBC/370

LIBC/370 2.30.2 changes the names `tmpnam()` returns (mvslovers/libc370#942). Programs have to be
linked again. A program that builds temporary data set names itself needs a part that differs per
task and per call.

## Sources

- https://github.com/mvslovers/httplua/issues/58#issuecomment-8109096364
- https://github.com/mvslovers/libc370/issues/942
- The trace is from a test build that is not in a repository.

## Not measured

- TK5 or any other system, or one CPU.
- A unit other than VIO.
- How this fits the other note's result that a second allocation of one name on the same volume
  fails with error `4704`: here both VIO allocations returned 0. The two tests differ in how the
  data set was requested, and the difference was not examined.
- Why the `OPEN` finds no DSCB was not traced in system code. `213-04` was not checked against a
  manual here.
