---
id: REL-117
title: Mandatory post-deployment health checks for critical services
domain: reliability
status: proposed
scope: post-deployment
rules:
  - health_check: Every deployment to a service classified as Critical must run an automated health‑check suite that validates latency, error rates, and downstream dependencies within five minutes of rollout.
  - rollback_trigger: If any health metric exceeds its defined threshold, the deployment is automatically rolled back.
---
Institutes a safety net for high‑impact services, reducing mean‑time‑to‑detect (MTTD) for regressions observed in two incidents where latency spikes went unnoticed for over ten minutes.