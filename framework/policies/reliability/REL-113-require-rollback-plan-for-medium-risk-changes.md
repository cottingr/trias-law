---
id: REL-113
title: Require rollback plan for medium‑plus risk changes
domain: reliability
status: proposed
scope: medium-risk-changes
rules:
  - rollback_documented: Every change classified as risk level 3 or higher must have a documented rollback procedure attached to the change ticket.
  - pre‑deployment_test: The rollback steps must be exercised in a staging environment before production deployment.
  - emergency_trigger: If a post‑deployment alert fires, the rollback can be triggered automatically via the approved script.
---
During the period, several medium‑plus risk changes were deployed without any rollback plan, extending outage durations when regressions were detected. This policy closes that safety gap by making rollback documentation and verification mandatory for higher‑risk work.