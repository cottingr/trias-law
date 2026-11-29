---
id: SEC-119
title: Enforce secret namespace isolation
domain: security
status: proposed
scope: kubernetes
rules:
  - least_privilege: Production secrets must reside in a dedicated secret store namespace and be consumable only by workloads labeled "environment: prod"
---
Separate secret stores for production and non‑production environments ensure that dev workloads cannot read production credentials, reducing the risk of secret exfiltration.