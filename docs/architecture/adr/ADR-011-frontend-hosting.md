# ADR-011 — Frontend hosting

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

The React/Vite build is a static authenticated application using the external REST API. (ADR-004, ADR-014; NFR-01, NFR-05)

## Decision

Vercel.

## Alternatives considered

- **Cloudflare Pages:** Strong static hosting and CDN alternative; similar low overhead.
- **Railway:** Consolidates deployment provider but a separate static-asset serving runtime may be less economical.

## Selection rationale

1. GitHub deployment and previews simplify review.
2. CDN-based static delivery supports responsive access across devices.
3. No dedicated frontend server is needed for the selected SPA.

## Trade-offs and consequences

Adds another vendor; hosting eligibility, bandwidth and preview security need attention. Backend secrets must never be embedded in the browser build.

## Follow-up and verification

Verify free-tier terms and beta eligibility, SPA routing, allowed origins, HTTPS, deployment secrets and preview isolation.
