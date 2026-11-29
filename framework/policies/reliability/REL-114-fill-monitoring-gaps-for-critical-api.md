---
id: REL-114
title: Fill monitoring gaps for critical API latency
domain: reliability
status: proposed
scope: monitoring-coverage
rules:
  - latency_alerts: All public‑facing payment APIs must emit latency metrics to the monitoring system and have alerts for 95th‑percentile latency > 200 ms.
  - dashboard: A real‑time dashboard aggregating these metrics must be maintained and reviewed daily.
  - audit: Quarterly audits must verify that the alert rules are active and correctly fire in test scenarios.
---
The payment API currently lacks latency alerts, which means performance degradations can go unnoticed until they impact customers. Implementing mandatory latency alerts and a review process ensures continuous visibility into API health.