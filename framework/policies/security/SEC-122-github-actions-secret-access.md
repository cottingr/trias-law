---
id: SEC-122
title: Tighten GitHub Actions secret access
domain: security
status: proposed
scope: ci-integrations
rules:
  - least_privilege: GitHub Actions workflows may request access only to secrets explicitly declared in the workflow file; no wildcard secret access allowed
---
Restricting GitHub Actions to only the secrets they explicitly declare prevents accidental exposure of unrelated credentials and aligns with the principle of least privilege.