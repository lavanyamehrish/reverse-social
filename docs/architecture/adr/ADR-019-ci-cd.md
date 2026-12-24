# ADR-019 — CI/CD pipeline

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

GitHub is the project source of truth; changes need automated verification before release. (PRD §11; NFR-03–04)

## Decision

GitHub Actions + Railway/Vercel native deployment integrations.

## Alternatives considered

- **Jenkins:** Highly configurable but requires separate server maintenance.
- **Platform-native deployment only:** Simple builds but less flexibility for consistent multi-layer quality gates.

## Selection rationale

1. Automates linting, type checks, regression tests and dependency/security checks.
2. Keeps review and version-controlled workflows in GitHub.
3. Uses native deployment integrations without operating a CI server.

## Trade-offs and consequences

GitHub usage limits and platform dependency remain. Required checks must be configured to block unsafe merges; deployment integration alone cannot guarantee quality. Migration timing and rollback must preserve data.

## Follow-up and verification

Define branch protection, secrets, environments, migration/rollback procedures, release checks and CI cost limits. No workflows or repository changes created here.
