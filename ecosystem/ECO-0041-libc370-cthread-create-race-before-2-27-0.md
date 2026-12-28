---
id: ECO-0041
title: libc370 before 2.27.0 — on two CPUs cthread_create() can free the handle of a thread that ended at once (S43E, SA03, S0C4)
status: tested
platform: [mvs38j]
sources:
  - "mvslovers/libc370#465 and PR mvslovers/libc370#735, throwaway MVS/CE containers with 2 CPUs"
  - "libc370 CHANGELOG 2.27.0 (#465); tag v2.27.0 contains 8bde89c, v2.26.0 does not"
  - "libc370 src/mvs/thread/@@ctcrtx.c and @@cthrd.asm, diff of PR #735"
verified_on: 2026-10-27
applies_to: [libc370]
tags: [libc370, cthread, cthread_create, cthread_self, attach, s43e, sa03, s0c4, multiprocessor]
related: [MVS-SUP-0013]
---

## The claims

1. **Before 2.27.0 `attach()` stored ATTACH's return code into `task->rc`**, the field
   the thread driver `CTHREAD` uses for the thread function's return code.
   `cthread_create_ex()` then read it back as the ATTACH result. A thread that had
   already returned non-zero looked like a failed ATTACH, and the cleanup freed the
   handle (control block, stack, termination ECB) under a subtask that was still
   ending. `[source: libc370 before #735]`
2. **Symptoms:** ABEND S43E (the freed ECB is posted at subtask end), SA03, S0C4,
   U0001, or a wrong value from `cthread_wait()`. All sporadic, and only with two or
   more CPUs (**MVS-SUP-0013**). `[tested]`
3. **`task->tcb` was stored by the creator after ATTACH**, so `cthread_self()` could
   return NULL inside a thread that started quickly. `[tested]`
4. **Fixed in 2.27.0:** ATTACH's R15 has its own variable, and `CTHREAD` stores its
   own TCB address in the handle before it calls the function. Both changes are needed:
   a build with only the C change still showed `cthread_self()` NULL. `[tested]`

libc370 is linked statically, so a program gets the fix when it is linked again.
`[inferred]`
