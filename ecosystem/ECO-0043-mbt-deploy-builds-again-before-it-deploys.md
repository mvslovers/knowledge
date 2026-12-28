---
id: ECO-0043
title: mbt deploy builds again before it deploys — a toolchain selected through PATH must be in effect for deploy as well as for build
status: tested
platform: [mvs38j]
sources:
  - "mbt cmd/mbt/main.go, cmdDeploy: doBuild() before the deploy (mbt#92, #66); read at v3.0.0 and on main (03c8704)"
  - "mvslovers/brexx370#611, comment of 2026-11-05: a measurement axis linked against the host libc370 because of this"
  - "The module sizes and the stale-object remark are from the inbox note of that measurement"
verified_on: 2026-11-05
applies_to: [mbt, libc370, brexx370]
tags: [mbt, deploy, build, sysroot, path, toolchain, measurement, make]
related: [ECO-0042, PM-2026-005]
---

## The claims

1. **`mbt deploy` runs a build first** and deploys what that build produced, not what an
   earlier `mbt build` left in `build/`. `[source: mbt main.go]`
2. **So a libc370 (or compiler) selected through `PATH` must be on `PATH` for both
   commands.** If only `mbt build` had it, `mbt deploy` rebuilds with the default
   toolchain, ends with exit 0 and delivers a plausible binary that is not the one
   under test. `[tested]`
3. `make deploy` in an mbt 2 style makefile is different: it packs what is already
   built. `[source: mbt mk/mbt.mk]`

## The check

Compare the size of the load module after the deploy with its size after the build.
BREXX 3.0.0 was 841,625 bytes with libc370 2.8.1 and 861,625 with 2.28.0; a "2.8.1
build" of 861,625 bytes was linked against 2.28.0.

Run `rm -rf build` after changing the libc370 or the sources. In the recorded case a
rebuild over the old `build/` kept stale objects; whether current mbt notices a changed
C library by itself was not checked.
