---
id: FIS-014
title: Run Rate Limit per User
domain: fiscal
status: proposed
scope: rate_limit
rules:
  - limit: 200 runs per user per hour
  - throttle: Excess runs receive 429 response
  - monitor: Intake logs rate limit breaches for audit
---
To prevent run congestion, each user may initiate at most 200 runs per hour. The Intake layer shall enforce this limit, returning HTTP 429 for excess attempts. All breaches are logged for audit and potential penalty.