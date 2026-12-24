# ADR-005 — Authentication and authorisation

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Invited eligible adults must consent; users may access only their own data. (FR-01, FR-33–36; NFR-03)

## Decision

Supabase Auth + FastAPI application-level authorisation.

## Alternatives considered

- **Firebase Auth:** Managed and scalable; adds a separate identity platform alongside PostgreSQL.
- **Custom authentication:** Greater control but substantially more credential, session and security engineering.

## Selection rationale

1. Managed identity reduces the burden of password and session handling.
2. Supports invitation-based beta access and integrates with the chosen PostgreSQL ecosystem.
3. FastAPI retains explicit control of eligibility, consent and resource-level permissions.

## Trade-offs and consequences

External provider dependency and coordinated identity/application data deletion. Authentication does not imply authorisation; every protected operation must enforce ownership. Demographics are not privileged roles.

## Follow-up and verification

Verify provider terms, retention and deletion; design token verification, session lifecycle, invitation policy, consent, cross-user isolation tests and account deletion.
