---
id: ARC-008
title: Enforce Gate Token and Schema Validation on All Inter-Component Calls
domain: architecture
status: proposed
scope: inter-component-communication
rules:
  - require_gate_token: All requests crossing component boundaries must present a valid Gate token verified by the Gate service.
  - mandate_schema_registry: Every message payload must conform to a schema registered in the central Schema Registry and validated prior to transmission.
---

All services must route inter‑component communication through the Gate, which will enforce token presence and schema validation. This guarantees that no action can be performed without proper authorization and that every message adheres to a single source‑of‑truth contract, preserving determinism and preventing drift across the system.