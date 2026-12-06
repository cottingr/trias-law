---
id: FIS-016
title: Enforce Real‑Time Run Rate Limits
domain: fiscal
status: proposed
scope: run-execution
rules:
  - max_rate_per_minute: 100
  - burst_window_seconds: 30
  - enforce_hard_cap: true
---
This policy introduces a hard, real‑time rate limit of 100 runs per minute with a 30‑second burst window. Any attempt to exceed the limit will be throttled automatically by the Intake service. The limit is applied uniformly across all model tiers, ensuring that spikes cannot push spend beyond the allocated budget ceiling. Violations are logged and trigger an alert to the Clerk for immediate review.