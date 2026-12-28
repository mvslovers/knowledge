---
id: MVS-JCL-0011
title: A line "/* REXX */" in column 1 ends DD * in-stream data — carry an exec with DD DATA,DLM=
status: tested
platform: [mvs38j]
sources:
  - "Jay Moseley V8 sysgen runs, 2026-11-14/15; logs not kept, the note is the record of the run"
verified_on: 2026-11-15
verified_platforms: ["Jay Moseley installMVS V8"]
applies_to: [brexx370, rexx370]
tags: [jcl, dd-star, dlm, in-stream, rexx, delimiter, comment]
related: [MVS-JCL-0010, ECO-0007]
---

## The claim

**`/*` in columns 1-2 is the end-of-data delimiter of `DD *`**, so the first line of a REXX
exec, `/* REXX */`, ends the stream before the exec has begun. Use another delimiter:

```
//SYSEXEC  DD DATA,DLM=@@
/* REXX */
...
@@
```

`[tested]` The same holds for any payload with `/*` or `//` in columns 1-2; an SMP `++JCLIN`
stream is the other common one (`ECO-0007`).
