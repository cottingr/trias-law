---
id: REL-116
title: Require dual-approval for changes impacting redundant component pairs
domain: reliability
status: proposed
scope: change-management
rules:
  - dual_approval: All changes that touch any member of a redundant pair must be approved by at least two separate engineers, one of whom is not the owner of either component.
---
Ensures that redundant architecture is not simultaneously compromised. This rule addresses recent near‑miss incidents where both members of a primary/secondary database pair were updated in a single pull request, leading to a brief loss of failover capability.