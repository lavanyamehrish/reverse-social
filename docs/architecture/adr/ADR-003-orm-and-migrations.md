# ADR-003 — ORM and migrations

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

We need explicit model relationships, transaction boundaries, asynchronous database access and controlled schema changes. (FR-10, FR-14, FR-19; NFR-03–04)

## Decision

SQLAlchemy 2.0 + Alembic + asyncpg.

## Alternatives considered

- **SQLModel:** Less boilerplate; SQLAlchemy offers more direct control for complex models and queries.
- **Raw SQL via asyncpg:** Maximum SQL control but requires more manual mapping, conventions and migration tooling.

## Selection rationale

1. SQLAlchemy provides mature relational modelling and explicit transactions.
2. Alembic records reproducible schema evolution in Git.
3. asyncpg supports asynchronous PostgreSQL access within FastAPI.

## Trade-offs and consequences

More boilerplate than SQLModel. Async session lifecycle, connection pools and migrations must be managed carefully; API schemas remain distinct from persistence models.

## Follow-up and verification

Define session/transaction scope, migration rollout and PostgreSQL integration tests; pin compatible dependencies.
