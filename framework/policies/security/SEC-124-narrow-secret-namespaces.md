---
id: SEC-124
title: Enforce Namespace‑Scoped Secret Access
domain: security
status: proposed
scope: secret-management
rules:
  - least_privilege: Services may only request secrets from a namespace that matches their deployment environment (e.g., prod‑service can only read prod/* secrets).
  - disallow: Wildcard secret patterns that span multiple environments.
---
Rationale:
Current secret retrieval policies allow patterns like "*/db‑password" which let lower‑environment jobs inadvertently read production credentials. This policy introduces explicit namespace boundaries, ensuring that services only access secrets belonging to their own environment, thereby mitigating secret leakage.