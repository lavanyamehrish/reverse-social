# ADR-010 — Backend deployment

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

The backend and scheduler need separate always-running processes from one codebase. (ADR-001, ADR-008, ADR-020; NFR-01–04)

## Decision

Railway + Docker.

## Alternatives considered

- **Render:** Managed application hosting and worker support; comparable alternative with different billing and service arrangements.
- **AWS EC2:** Greater infrastructure control; manual server management and more operational work.

## Selection rationale

1. Managed deployment, secrets and logs reduce operational overhead.
2. Supports the API and dedicated scheduler runtime without managing servers.
3. Docker provides consistent, portable environments and simplifies later migration.

## Trade-offs and consequences

Two continuously running processes may incur costs. Less infrastructure control than self-managed EC2; availability and resource sizing depend on the selected hosting plan.

## Follow-up and verification

Verify current pricing, uptime/sleep behaviour, regions, worker support, budget controls, health checks and deployment rollback; design production configuration.
