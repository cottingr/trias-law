---
id: FIS-015
title: Referral Processing Time Box and Cost Adjustment
domain: fiscal
status: proposed
scope: referral
rules:
  - max_duration: 5 minutes per referral
  - penalty: If a referral exceeds max_duration, cost is capped at 150% of expected estimate
  - alert: Clerk alerts ops team on each overrun event
---
Referral handling shall be bounded to 5 minutes. If a referral exceeds this, its cost is capped at 150% of the pre‑estimated cost, and an alert is raised. This prevents runaway referral expenses while ensuring compensation for genuine effort.