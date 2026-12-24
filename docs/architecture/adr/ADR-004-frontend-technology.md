# ADR-004 — Frontend technology

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

The MVP needs responsive, private onboarding, check-ins, plan review and dashboard workflows, not SEO or server rendering. (FR-02–04, FR-12–24, FR-25; NFR-05–06)

## Decision

React + TypeScript + Vite.

## Alternatives considered

- **Next.js:** Full-stack rendering and routing capabilities; additional runtime and architecture are unnecessary for this authenticated API-driven MVP.
- **Flutter:** Native mobile reuse is attractive; web accessibility and a different UI ecosystem would require more effort.

## Selection rationale

1. React components and TypeScript support maintainable typed interfaces.
2. Vite provides a straightforward development and static production build.
3. A web-first interface integrates with FastAPI and offers low-cost hosting without a separate frontend server.

## Trade-offs and consequences

No native mobile application is included. Responsive behaviour, browser limitations and accessibility must be tested explicitly; PWA/native expansion is not decided.

## Follow-up and verification

Define frontend routes, component conventions and browser/device support during HLD/LLD.
