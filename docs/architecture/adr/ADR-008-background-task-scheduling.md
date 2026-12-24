# ADR-008 — Background task scheduling

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Daily/weekly reminders and periodic consistency/capacity evaluation require local-time scheduling and recovery. (FR-11, FR-25–32; PRD §6; NFR-04)

## Decision

APScheduler + PostgreSQL-backed task tracking.

## Alternatives considered

- **Celery + Redis:** Scalable distributed task processing; adds broker infrastructure and operational complexity.
- **Managed cron:** Low maintenance, but local-time per-user scheduling and reliable job state still need application logic; provider dependency.

## Selection rationale

1. Avoids an additional broker for a very small pilot.
2. Supports scheduled execution while the application owns timezone-aware rules.
3. Durable task tracking can support recovery, deduplication and later transition to a distributed queue.

## Trade-offs and consequences

Run one dedicated scheduler runtime using the same backend codebase. Idempotent tasks and database constraints are required; retries cannot guarantee exactly-once email delivery unless the delivery boundary is also handled. Dashboard progress must not depend on scheduler availability.

## Follow-up and verification

Design task ownership, transaction boundaries, execution/deduplication keys, restart/catch-up policy, retries and local-time/DST tests; verify CL-02–05 and CL-07 rules before affected implementation.
