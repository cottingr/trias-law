---
id: SEC-118
title: Limit CI service account storage access
domain: security
status: proposed
scope: ci-pipelines
rules:
  - least_privilege: CI service accounts may read/write only to buckets prefixed with "ci-" and must not have object admin on unrelated buckets
---
The CI pipeline service accounts shall be scoped to a dedicated bucket namespace (e.g., `ci-*`). This prevents accidental or malicious modification of production or shared data stores and aligns with least‑privilege principles.