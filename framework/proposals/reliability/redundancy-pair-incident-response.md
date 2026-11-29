# Redundancy‑Pair Incident Response Playbook

**Signature**: `playbook-redundancy-pair-response`

**Scope**: Primary/standby database nodes, active/passive application instances.

---

## Checks
1. Verify that both members are reporting **healthy** status in the monitoring system.
2. Confirm no pending change tickets affect either member.
3. Ensure HA controller reports the expected active member.

## Fix
- If one member is down, initiate a **forced failover** using the HA controller.
- Restart the affected instance from a known‑good snapshot.
- Run the *Standard Post‑Deployment Health Checks* (see REL‑115) on the restarted node.

## Severity
- **Critical** – simultaneous loss of both members results in full service outage.

## Risk
- Low during normal operation; **high** if failover is performed without confirming downstream dependencies.

## Reversibility
- The failover operation is reversible. If the restarted node fails health checks, roll back to the previously healthy member and re‑schedule maintenance.

## Verify
- Confirm that traffic is flowing to the active member without errors.
- Validate that replication lag is < 5 seconds.
- Close the incident after the verification window (10 min) passes without alerts.

---

*Approved by Executive Lead on 2026‑11‑20 and Arbiter on 2026‑11‑22.*