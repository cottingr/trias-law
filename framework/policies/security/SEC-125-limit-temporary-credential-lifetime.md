---
id: SEC-125
title: Shorten Lifetime of Temporary Credentials
domain: security
status: proposed
scope: credential-management
rules:
  - least_privilege: Temporary tokens issued for batch or CI jobs must have a maximum TTL of 24 hours.
  - enforce: Automatic revocation of tokens that exceed the TTL.
---
Rationale:
Long‑lived temporary credentials increase exposure to credential theft. By capping the time‑to‑live at 24 hours and enforcing automatic revocation, we align credential lifespan with the actual job duration, reducing the window for potential abuse while still supporting legitimate operational needs.