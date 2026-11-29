---
id: SEC-120
title: Restrict egress network allow‑list
domain: security
status: proposed
scope: network
rules:
  - least_privilege: Egress allow‑list must include only approved IPv4 CIDR ranges required for external services; default to deny‑all
---
By limiting outbound traffic to known IP ranges, the attack surface is reduced and unintended data exfiltration paths are closed.