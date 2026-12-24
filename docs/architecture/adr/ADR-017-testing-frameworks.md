# ADR-017 — Testing frameworks

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Functional correctness, deterministic rules, security, reliability and accessibility require multiple test layers. (FR-01–38; NFR-01–08; PRD §9.4)

## Decision

Pytest + HTTPX; Vitest + React Testing Library; Playwright.

## Alternatives considered

- **unittest / Postman-Newman:** Viable backend/API tools; Pytest plus HTTPX more naturally support reusable Python tests.
- **Jest / Enzyme:** Existing frontend test approaches; Vitest and React Testing Library better align with the selected build stack and behaviour-based testing.
- **Cypress:** Viable end-to-end browser automation; Playwright selected for cross-browser user journey coverage.

## Selection rationale

1. Covers domain rules, API contracts, UI behaviour and full journeys.
2. Works naturally with FastAPI and the React/Vite stack.
3. Automated regression coverage supports safe iteration and CI gates.

## Trade-offs and consequences

Multiple suites require maintenance and stable fixtures. Test PostgreSQL-specific behaviour using PostgreSQL, not SQLite; AI evaluation is a separate workstream and should not be replaced by mocked unit tests.

## Follow-up and verification

Define traceability to PRD, test levels, environments, synthetic fixtures, recovery, cross-user access, accessibility, load and AI quality/safety tests.
