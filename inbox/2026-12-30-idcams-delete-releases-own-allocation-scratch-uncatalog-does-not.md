# MVS 3.8j: IDCAMS DELETE releases the address space's own allocation of the data set, SCRATCH + UNCATALOG do not

Measured 2026-12-30 in throwaway MVS/CE and TK5 containers, with the same result on both. Source: mvslovers/libc370#990 and PR #991; test program `test/mvs/tstrmhld.c` with `jcl/tstrmhld.jcl`.

A program deletes a cataloged, sequential, single-volume data set that its own address space has allocated (but not open), then allocates the same name again with SVC 99, `DISP=(NEW,CATLG)`. IDCAMS is called by the program with `LINK`, in the same address space. All allocations that held the data set were `SHR`.

## Measured twice, independently, on both systems

1. After IDCAMS `DELETE` the name can be allocated `NEW` again.
2. After `SCRATCH` + `UNCATALOG` it cannot, although both succeed and catalog entry and DSCB are gone: SVC 99 ends with return code 4, error X'0448'.
3. Exception to 1: when the data set is the second one of a DD concatenation, `NEW` fails with X'0448' after IDCAMS `DELETE` too.

Result of `DISP=NEW` after the delete. The IDCAMS column is libc370 2.30.4 (`remove()` always calls IDCAMS), the other one 2.30.5 (`SCRATCH` + `UNCATALOG`):

| Data set held by | IDCAMS `DELETE` | `SCRATCH` + `UNCATALOG` |
|---|---|---|
| nothing (batch, TSO) | rc 0 | rc 0 |
| SVC 99 allocation of the program (batch, TSO) | rc 0 | X'0448' |
| one JCL DD, two JCL DDs | rc 0 | X'0448' |
| TSO `ALLOCATE` | rc 0 | X'0448' |
| JCL DD, second data set of a concatenation | X'0448' | X'0448' |

"Releases the allocation" is concluded from `NEW` working again; the DSABs were not looked at.

## Observed directly in one of the two measurements only

4. SVC 99 information retrieval (`S99VRBIN`) with the text unit `DINDSNAM` answers return code 4, error X'0440' when the address space does not have the data set allocated. The second measurement did not print the code; it confirmed it only through the behaviour of a program that branches on it.

## Not measured

- A data set allocated under a data set alias of its name.
- The first data set of a concatenation.
- A system without a security product.
- Why IDCAMS leaves the concatenated one allocated; no system code was read.

## Consequence

A program that replaces IDCAMS `DELETE` by `SCRATCH` + `UNCATALOG` has to release its own allocations itself, or ask first with information retrieval and leave an allocated data set to IDCAMS. libc370's `remove()` does the latter since PR #991.
