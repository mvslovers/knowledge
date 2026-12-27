# The 32768th LOAD of the same module without a DELETE fails with S906

Measured 2026-12-26 in a throwaway MVS/CE container (one CPU), batch job IRXLEAK4, container-local
JOB00044, `REGION=8M`. Found while looking for the storage loss in mvslovers/httprexx#34.

## Finding

One task issues `LOAD` for the same module again and again and never issues `DELETE`. 32,767 LOADs
work, number 32,768 fails:

```
10.11.19 JOB   44  $HASP373 IRXLEAK4 STARTED - INIT  1 - CLASS A - SYS MVSC
10.11.51 JOB   44  IEA703I 906    IRXLEAK4 S1       MODULE ACCESSED IRXANCHR
...
28672 LOADs without DELETE done
LOAD number 32768 failed
```

The step itself did not abend. The program loads with libc370's `__load()`, which codes `ERRET=` on
the LOAD, so the failure comes back as a null entry point. The program then ended by itself with
condition code 4. The 906 is visible only in the `IEA703I` message.

## How it was measured

- Program `IRXLEAK`, `PARM='LOADONLY 70000'`, cc370 1.4.0, libc370 2.6.1. The loop:

  ```c
  for (k = 1; k <= max; k++) {
      if (!__load(NULL, "IRXANCHR", &lsize, &lac)) {
          printf("LOAD number %d failed\n", k);
          return 4;
      }
      if (k % 4096 == 0) printf("%d LOADs without DELETE done\n", k);
  }
  ```

- `__load(NULL, ...)` is `BLDL` plus `LOAD DE=,DCB=0,ERRET=` (libc370 `src/mvs/link/@@load.c`, v2.6.1).
- The module is `IRXANCHR` from REKX/370 `1e5d941`, a data module linked REUS and not RENT, found
  through STEPLIB.
- Source of this note: the job output of JOB00044 and the program source, both kept with the
  investigation of httprexx#34 (not in a repository).

## What follows

A long-running program that loads a module per request and never deletes it stops being able to load
it after 32,767 LOADs. Every LOAD needs its DELETE, or the module is loaded once and kept.

## Not measured

- Whether the limit holds per task or per address space. Only one task was loading.
- Which counter runs out. 32,767 is the largest signed halfword value, which suggests a halfword
  count, but no control block was looked at.
- A RENT module, `LOAD EP=`, or a module from the link list or LPA.
- LOAD without `ERRET=`.
- TK5.
