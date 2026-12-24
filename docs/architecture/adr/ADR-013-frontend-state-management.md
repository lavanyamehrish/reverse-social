# ADR-013 — Frontend state management

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Most data is server-owned: goals, plans, check-ins, progress and authenticated user state. (FR-05–29, FR-33; NFR-03)

## Decision

TanStack Query + React state/Context.

## Alternatives considered

- **Redux Toolkit + RTK Query:** Provides robust centralised state, but adds abstractions for limited shared client-side state.
- **Zustand + TanStack Query:** Useful for complex cross-page client state; unnecessary until that complexity is demonstrated.

## Selection rationale

1. Separates server cache from local UI state.
2. Handles fetching, loading, cache invalidation and synchronisation.
3. Avoids unnecessary global-store boilerplate and maintenance.

## Trade-offs and consequences

Plan/cache invalidation must be designed deliberately. Clear sensitive cached state on logout/account switch; do not persist personal data caches to browser storage by default. Future complex shared state may justify Zustand.

## Follow-up and verification

Specify query keys, mutation/error handling, session boundaries and cache invalidation; test account switching.
