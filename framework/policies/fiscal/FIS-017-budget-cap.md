---
id: FIS-017
title: Mandatory Full Accounting of All Runs Against Monthly Budget
domain: fiscal
status: proposed
scope: budgeting
rules:
  - require_preflight_budget_check: true
  - reject_run_if_budget_exceeded: true
  - audit_all_runs_daily: true
---
All run requests must pass a pre‑flight budget verification that confirms remaining budget after the run’s estimated cost. If the run would push the monthly spend beyond 100 % of the allocated budget, the request is rejected outright. A daily audit aggregates every run’s actual cost, reconciles it with the budget ledger, and flags any discrepancy for the Clerk. This closes leaks where unaccounted runs silently erode the cap.