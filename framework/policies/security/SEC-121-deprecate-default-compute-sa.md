---
id: SEC-121
title: Deprecate default Compute Engine service account
domain: security
status: proposed
scope: compute
rules:
  - least_privilege: The default Compute Engine service account must not be used; workloads must be assigned custom service accounts with only the permissions they require
---
The default Compute Engine service account carries Owner privileges, which is excessive for most workloads. Replacing it with narrowly scoped custom accounts enforces least privilege.