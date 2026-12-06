---
id: ARC-009
title: Enforce Central Schema Validation for Inter-Service Messaging
domain: architecture
status: proposed
scope: interservice-communication
rules:
  - reference_schema: All messages must include a schema ID from the central Schema Registry
  - producer_validation: Producers must validate payloads against the referenced schema before sending
  - consumer_validation: Consumers must validate inbound payloads against the same schema
  - versioning: Schema changes must be backward compatible and accompanied by a version bump
---
All inter‑service messages are required to reference a versioned schema stored in the central Schema Registry. Producers must perform schema validation prior to emission, and consumers must re‑validate on receipt. Schema evolution must preserve backward compatibility and be explicitly versioned. This policy eliminates drift caused by undocumented message contracts and ensures deterministic handling of cross‑component data.