---
id: ECO-0033
title: An unbounded "until ./sysgen.py --CONTINUE" retry turns a permanent error into a CI run that hangs until the 6-hour cancel
status: tested
platform: [mvs38j]
sources:
  - "GitHub Actions run 39201141487 of MVS-sysgen/sysgen (PR #64, 2026-10-19), log read 2026-12-28: 1835 'Failed, rerunning'; 'Release latest of MVS-sysgen/RAKF has no asset named rakf-tools.xmit'; HTTP 403 rate limit"
  - "MVS-sysgen/sysgen commit f392037 (2-hour limit on the retries, always upload the logs)"
verified_on: 2026-12-28
applies_to: [mvs-docker]
tags: [ci, github-actions, sysgen, mvs-ce, retry, timeout, release-asset, rate-limit, rakf]
related: []
---

## The claim

The MVS/CE workflow restarted a failed sysgen step with `until ./sysgen.py ... --CONTINUE; do
echo "Failed, rerunning"; done`. A failure that no restart can cure then loops until GitHub
cancels the job after six hours, and the run looks like a hang. `[tested]`

## The case

Step 8 asked the rolling `latest` release of RAKF for `rakf-tools.xmit`; that release had only
`install_rakf.jcl`. `sysgen.py` raised, the loop restarted it, **1,835 times**, from 05:15 to
10:46 UTC. The log carries the missing-asset exception 943 times; further attempts failed
with `HTTP Error 403: rate limit exceeded` against the GitHub API, so the retrying also
exhausted the API quota.

Other cancelled runs of that repository were not examined.

## Rules

- Bound a retry by count or time; `f392037` set a 2-hour limit and always uploads the logs.
- Read the **first** failure in a long retry log, not the last.
- A download from a rolling `latest` release breaks when the release changes its assets;
  pin the tag.
