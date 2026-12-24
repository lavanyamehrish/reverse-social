# ADR-002 — Database selection

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Goals, habits, effective-dated plans, check-ins and progress need relational integrity and reliable history. (FR-05–14, FR-17–19, FR-25–29, FR-33–34; NFR-03–04)

## Decision

PostgreSQL.

## Alternatives considered

- **MongoDB:** Flexible document structures; relational integrity and cross-entity consistency require more application-level coordination.
- **SQLite:** Simple and inexpensive locally; concurrent managed deployment and growth impose limitations.

## Selection rationale

1. Relational constraints model goal/habit/plan relationships naturally.
2. ACID transactions protect approvals and acknowledged check-ins.
3. Mature PostgreSQL supports growth, JSONB for appropriate structured data, and optional row-level isolation controls.

## Trade-offs and consequences

Managed PostgreSQL adds infrastructure compared with SQLite. JSONB should not replace relational constraints; data isolation must be enforced and tested regardless of database features.

## Follow-up and verification

Design schema, target history, transactional boundaries, retention, backup and recovery; database version remains to be selected.
