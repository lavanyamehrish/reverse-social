# ADR-001 — Backend framework

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

The backend owns deterministic validation, authorisation, scheduling and progress, as well as AI workflows. (FR-08–19, FR-22–29; NFR-01–04)

## Decision

Python + FastAPI.

## Alternatives considered

- **Django + Django REST Framework:** Strong built-in authentication, ORM and administration; more framework conventions and functionality than this MVP needs.
- **NestJS:** Structured TypeScript architecture; switching away from the existing Python/AI ecosystem increases development effort.

## Selection rationale

1. Python familiarity reduces implementation effort.
2. Pydantic validation and asynchronous external calls suit structured AI requests.
3. Automatic OpenAPI contracts and flexible module boundaries support long-term maintenance.

## Trade-offs and consequences

FastAPI is lightweight but does not supply all persistence, authentication and background-task components. Those responsibilities must be composed explicitly. Framework choice alone does not establish performance or operating cost.

## Follow-up and verification

Define application/module conventions in HLD; verify standard actions and AI latency under beta load.
