# ADR-018 — Logging and monitoring

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

We need diagnosable faults, latency/AI-cost visibility and privacy-preserving operations. (FR-33–36; NFR-01–04)

## Decision

Structured backend logging + Sentry; Railway/Vercel infrastructure logs.

## Alternatives considered

- **Prometheus + Grafana:** Powerful self-managed metrics and dashboards; disproportionate infrastructure effort for beta.
- **Platform logs only:** Minimal setup but less centralised frontend/backend error visibility.

## Selection rationale

1. Centralised error tracking makes failures easier to diagnose.
2. Avoids dedicated monitoring infrastructure.
3. Structured, sanitised events support reliability and latency investigation.

## Trade-offs and consequences

External monitoring is another data processor. Disable session replay and unnecessary data collection; never transmit secrets, journal evidence, personal goals, reflections or AI prompts. Record operational latency/failure/token counts without sensitive content. Product analytics require separate explicit consent.

## Follow-up and verification

Verify Sentry/provider pricing, retention and deletion terms; define sanitisation, access, alerting and tests covering exception bodies, breadcrumbs, URL/query data and third-party telemetry.
