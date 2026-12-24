# ADR-020 — Architecture pattern

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

A focused pilot needs cohesive business rules and reliable transactions with minimal distributed complexity. (PRD §2–8, §11; ADR-001, ADR-008, ADR-010)

## Decision

Modular monolith with a dedicated scheduler runtime sharing the backend codebase.

## Alternatives considered

- **Microservices:** Independent scaling and deployments, but introduces service coordination, distributed data consistency and greater operating effort.
- **Serverless-first:** Can reduce idle compute, but scheduling, cold-start behaviour and stateful workflows add platform constraints.

## Selection rationale

1. Fewer deployment boundaries and simpler transactional behaviour.
2. Clear internal domain boundaries support testing and maintenance.
3. Modules can be extracted later when measured scale or operational needs justify it.

## Trade-offs and consequences

API modules initially scale together. Separate scheduler execution is not a microservice architecture; it shares domain services and persistence. Preliminary modules: Identity & Consent, Goals & Habits, Planning, Check-ins, Progress & Capacity, Weekly Reflection, AI Integration, Reminders, Privacy & Data Lifecycle, Beta Evaluation.

## Follow-up and verification

Refine module dependencies, ownership, transaction boundaries and interfaces during HLD/LLD; validate capacity and failure recovery before release. Do not add an enterprise tenancy model for the expanded beta audience.
