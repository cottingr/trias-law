---
id: FIS-018
title: Prohibit Zero‑Charge for Timed‑Out Runs
domain: fiscal
status: proposed
scope: billing
rules:
  - charge_minimum_fee_for_timeout: 0.001
  - log_timeout_with_cost: true
  - disallow_zero_charge_entries: true
---
Timed‑out runs must incur a minimal non‑zero fee (e.g., $0.001) to ensure every execution is reflected in the cost ledger. The system logs the timeout event together with the imposed fee, and any attempt to record a zero‑charge entry is rejected. This eliminates the loophole that allowed runs to complete without cost impact, preserving the integrity of the spending cap.