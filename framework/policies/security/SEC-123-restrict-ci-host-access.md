---
id: SEC-123
title: Restrict CI Agents Host Access
domain: security
status: proposed
scope: ci-pipelines
rules:
  - least_privilege: CI jobs are limited to read/write only within their dedicated workspace directory.
  - disallow: Host‑wide file system access, including /etc, /var, and root directories.
---
Rationale:
CI pipelines frequently run with elevated permissions to simplify tooling, but this creates an unnecessary attack surface. By confining each job to its own workspace and denying host‑wide paths, we reduce the risk of supply‑chain attacks while preserving build functionality. Existing policies (SEC-001, SEC-102) already mandate least‑privilege; this proposal tightens the concrete filesystem scope for CI agents.