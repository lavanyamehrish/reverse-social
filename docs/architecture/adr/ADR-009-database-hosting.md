# ADR-009 — Database hosting

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Managed database operation should provide secure connectivity, persistence and low administration. (FR-33–36; NFR-03–04)

## Decision

Supabase managed PostgreSQL.

## Alternatives considered

- **Neon:** Managed PostgreSQL with attractive deployment simplicity; separate identity integration.
- **AWS RDS:** More control and enterprise infrastructure options; higher operational effort for a small pilot.

## Selection rationale

1. Consolidates hosting with the approved authentication provider.
2. Retains ordinary PostgreSQL compatibility with SQLAlchemy and Alembic.
3. Reduces maintenance and keeps a future standard PostgreSQL migration feasible.

## Trade-offs and consequences

Concentrates provider dependency. Browser clients must not directly access application tables; backend controls application data. Row-level security is an additional option, not a substitute for access checks (privileged credentials may bypass it).

## Follow-up and verification

Verify plan limits, connection pooling compatibility, region, backup/restore, pricing and deletion including backups; choose access roles and isolation design.
