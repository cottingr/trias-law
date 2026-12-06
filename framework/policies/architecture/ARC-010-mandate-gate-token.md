---
id: ARC-010
title: Require Gate Token for All Mutating Operations
domain: architecture
status: proposed
scope: system-actions
rules:
  - token_required: Any request that creates, updates, or deletes a resource must present a valid Gate token
  - token_issuance: Gate tokens are issued exclusively via the Privilege Expansion process
  - reject_invalid: Services must reject requests lacking a valid token with HTTP 403
  - audit_logging: All token‑ed actions must be recorded in immutable audit logs with token identifier and decision outcome
---
To preserve the deterministic action path, any operation that changes system state must be authorized through the Gate token mechanism. Tokens are granted only through the privileged Privilege Expansion workflow, preventing unauthorized state changes. Services must enforce token checks and produce audit‑ready logs, thereby closing the bypass risk observed in background workers and ensuring all state‑mutating actions are traceable and controlled.