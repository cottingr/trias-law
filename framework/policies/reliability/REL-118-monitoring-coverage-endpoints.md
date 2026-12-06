---
id: REL-118
title: Ensure monitoring coverage for all external‑facing endpoints
domain: reliability
status: proposed
scope: monitoring
rules:
  - endpoint_monitor: All HTTP/S endpoints exposed to customers must have latency and error‑rate alerts configured in the central monitoring system.
  - audit_cycle: A quarterly audit must verify that no new endpoint is deployed without corresponding alert rules.
---
Closes the current blind spot where three recently launched API endpoints lacked alerting, contributing to delayed response during an outage.