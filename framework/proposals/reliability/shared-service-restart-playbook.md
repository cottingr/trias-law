# Shared Service Restart Playbook

**Signature**: `playbook-shared-service-restart`

**Scope**: Metrics aggregator, config service, logging collector.

---

## Checks
1. Obtain written approval from all consuming team owners (recorded in the change ticket).
2. Verify that the service has **graceful shutdown** support.
3. Ensure that dependent services have fallback paths or can tolerate temporary metric loss.

## Fix
- Drain traffic from the service using the provided `drain` command.
- Perform the restart.
- Re‑enable traffic and monitor dependent services for any error spikes.

## Severity
- **Medium** – loss of metrics may hide other incidents.

## Risk
- Medium if dependent services do not have metric‑loss tolerance.

## Reversibility
- If post‑restart health checks fail, roll back to the previous version using the stored container image tag.

## Verify
- Confirm that all expected metrics resume within 5 minutes.
- Validate no downstream alerts were triggered during the restart window.

---

*Adopted following policy REL‑112.*