---
id: REL-112
title: Mandatory approval for shared‑service restarts
domain: reliability
status: proposed
scope: shared-service-restarts
rules:
  - approval_required: Any restart of a service classified as "shared" (used by >1 team) must obtain written approval from all consuming owners.
  - change_ticket: The restart must be recorded in a change ticket linked to the approval.
  - monitoring_window: A post‑restart monitoring window of at least 10 minutes is required to confirm metric stability.
---
Shared services such as the metrics aggregator and the configuration authority have been restarted without cross‑team consent, leading to metric loss and downstream alerts. This policy enforces a formal approval workflow and a monitoring window to verify that the restart does not disrupt dependent systems.