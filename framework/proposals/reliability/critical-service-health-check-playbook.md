# Critical Service Health Check Playbook

**Signature**: Reliability Engineering Team

## Checks
- Verify service reports `ready` status via `/health` endpoint.
- Ensure database connection pool usage remains below 70%.
- Confirm downstream dependencies respond within their SLA limits.

## Fix
If any check fails, trigger an automated rollback using the CI/CD pipeline to the previously stable version.

## Severity
High

## Risk
Deploying broken code to a critical service may cause widespread outage.

## Reversibility
Immediate rollback to the last known good release.

## Verify
After rollback, re‑run the health‑check suite and confirm that all metrics have returned to baseline values.