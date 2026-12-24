# ADR-014 — API architecture

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Resource-oriented workflows need explicit contracts between React and FastAPI. (FR-05–32; NFR-01, NFR-03)

## Decision

REST + OpenAPI; versioned JSON endpoints under /api/v1/.

## Alternatives considered

- **GraphQL:** Flexible client queries but adds schema, resolver and authorisation complexity not justified by MVP.
- **gRPC:** Efficient internal service communication; adds tooling and browser integration overhead for a monolith with public web client.

## Selection rationale

1. Goals, habits, plans and check-ins naturally map to resource-oriented HTTP APIs.
2. FastAPI generates OpenAPI documentation.
3. Explicit contracts simplify integration, testing and maintenance.

## Trade-offs and consequences

Complex views may require multiple calls; dedicated aggregate endpoints can be considered without introducing GraphQL. HTTP status, validation and authorisation need consistent semantics.

## Follow-up and verification

Define endpoint contracts, error envelope, pagination where needed, idempotency, auth enforcement and versioning in API design; detailed endpoints remain unapproved.
