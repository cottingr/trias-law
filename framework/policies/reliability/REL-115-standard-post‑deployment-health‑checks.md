---
id: REL-115
title: Standard post‑deployment health checks per system class
domain: reliability
status: proposed
scope: post-deployment-checks
rules:
  - service‑class‑checks: Each system class (stateless service, stateful database, batch job) must define a minimum health‑check suite that runs automatically after deployment.
  - verification_window: The health‑check suite must complete successfully within a defined verification window (e.g., 5 min for services, 15 min for databases).
  - block_commit: If any check fails, the deployment is automatically rolled back and an incident ticket is opened.
---
Post‑deployment verification is currently ad‑hoc, leading to silent failures (e.g., backup jobs not emitting health metrics). This policy institutionalizes a uniform health‑check framework that automatically validates core functionality before a change is considered successful.