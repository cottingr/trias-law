---
id: REL-111
title: Enforce dual‑redundancy change isolation
domain: reliability
status: proposed
scope: redundant-pair-changes
rules:
  - separate_change_requests: Each member of a redundant pair must be changed in separate change tickets.
  - independent_approval: Each ticket requires independent owner approval.
  - deployment_block: CI/CD pipelines must block if a commit targets both members of a redundant pair.
---
Redundant pair components (primary/standby, active/passive) must never be altered in the same change. This rule eliminates the observed pattern where both nodes were restarted together, causing an outage. By requiring distinct tickets, separate approvals, and an automated block, we guarantee at least one healthy member remains operational throughout any change.