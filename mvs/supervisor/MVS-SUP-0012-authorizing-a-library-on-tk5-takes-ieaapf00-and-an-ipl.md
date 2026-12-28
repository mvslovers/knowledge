---
id: MVS-SUP-0012
title: Authorizing a load library on TK5 takes an entry in SYS1.PARMLIB(IEAAPF00) and an IPL
status: tested
platform: [mvs38j]
sources:
  - "Throwaway TK5 Update 5 container, UFSD 1.5.1 release candidate installed through SMP, 2026-10-26: the inbox note of the run (PARMLIB diff, re-IPL commands, messages)"
  - "ufsd v1.5.1 release notes, 'Started from an APF-authorized library this time' (same configuration, same UFSD007I line)"
  - "ufsd docs/installation.md: the APF list is read at IPL only"
verified_on: 2026-10-26
applies_to: [ufsd, httpd, ftpd, mvsmf]
tags: [apf, authorization, ieaapf00, parmlib, ipl, tk5, d-prog-apf, ac1]
related: [MVS-LNK-0010, ECO-0001]
---

## The claims

1. **On TK5 a library becomes APF-authorized through `SYS1.PARMLIB(IEAAPF00)` and an
   IPL.** `[tested]`
2. **`D PROG,APF` is not a valid command on MVS 3.8j.** `[tested]`
3. There is no dynamic APF on TK5, so the entry cannot be added to a running system.
   `[assumed]` (the maintainer's statement; adding one dynamically was not tried)

## Evidence

One entry was appended. The entry that used to be last gets a trailing comma, the new
last one has none:

```
$ diff apf.orig apf.new
5c5,6
<  EXH.ESPLIB TK5002                                                      00000517
---
>  EXH.ESPLIB TK5002,
>  UFSD.LINKLIB TSO001                                                    00000617
```

Then a controlled re-IPL, with these commands at the Hercules console before the IPL:
`/F BSPPILOT,SHUTNOW`, `/$PJES2`, `/Z EOD`, `/QUIESCE`.

The same module before and after:

```
before:  UFSD007I AUTHORIZED BY SVC (MODULE KEY 8)
after:   UFSD007I AUTHORIZED BY LIBRARY (MODULE KEY 0)
         UFSD001I UFSD 1.5.1 READY -- 3 DISKS, 78K CSA, 64 SESSIONS, 256 FILES
```

The server then passed its MVS tests (446 assertions, batch and TSO, 0 failures) and
stopped and restarted cleanly. `[tested]`

## Why test this path at all

An `AC(1)` program loaded from an APF library is fetched in **key 0**
(**MVS-LNK-0010**). A program tested only through SVC authorization (**ECO-0001**)
never runs that way.
