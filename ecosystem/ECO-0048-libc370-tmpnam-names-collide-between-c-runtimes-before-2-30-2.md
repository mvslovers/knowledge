---
id: ECO-0048
title: libc370 before 2.30.2 — tmpnam() and tmpfile() start at TMP00001 in every C runtime, and concurrent use in one address space abends S213-04
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#942 and PR #943: red/green, 32 C runtimes on 8 tasks, throwaway MVS/CE container with 2 CPUs; test/mvs/tsttmpu.c"
  - "libc370 src/stdio/tmpnam.c at v2.30.2; CHANGELOG 2.30.2; tag v2.30.2 contains ca33a69"
  - "mvslovers/httplua#58: 6 and 9 S213 in 200 concurrent requests with libc370 2.6.1"
verified_on: 2026-12-27
applies_to: [libc370, httplua, httpd]
tags: [libc370, tmpnam, tmpfile, temporary-data-set, s213, 213-04, clibgrt, multitasking, lua]
related: [MVS-JCL-0003, MVS-JCL-0006]
---

## The claims

1. **Before 2.30.2 `tmpnam()` returned `&&TMPnnnnn` from a counter in the CLIBGRT**, so
   every C runtime of an address space (for example one per request of a server)
   started at `&&TMP00001`. `tmpfile()` is built on it. `[source: libc370#942]`
2. **Two runtimes that allocate in the same second get one data set**, and the one that
   still uses it can abend S213-04 (**MVS-JCL-0006**). In Lua this reaches
   `io.tmpfile()` and `os.tmpname()`. `[tested]`
3. **Fixed in 2.30.2:** the name is `&&` and 8 characters from the microsecond of the
   TOD clock, taken under an ENQ with `SCOPE=STEP`; a name comes again after more than
   six days. `[source: libc370 v2.30.2]`

| 32 runs | S213 | streams right | names alike |
|---|---|---|---|
| linked with 2.30.0 | 10 runs | 216 of 256 | 336 of 352 |
| linked with the fix | 0 | 256 of 256 | 0 of 512 |

`[tested]` (PR #943)

## When upgrading

- **Relink every program of the address space.** Programs linked with an earlier
  release can still collide with each other, though not with a relinked one.
- A program that looks for `TMP` in these names has to change.
- Not tested with the fix: TK5, TSO foreground.
