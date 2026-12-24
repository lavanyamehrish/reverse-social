# Reverse Social — High-Level Design (HLD)

| Field | Value |
| --- | --- |
| Version | 1.0 |
| Status | Approved architecture baseline — HLD-01–08 |
| Owner | System Architecture |
| Requirements baseline | PRD v1.1 |
| Architecture baseline | ADR-001–020 |
| Intended repository path | `docs/architecture/HLD-v1.md` |

## Scope and design constraints

This document consolidates the eight approved HLD decisions. It complements, rather than replaces, the approved PRD and ADRs. It does not specify database tables, API payload schemas, exact authentication flows, AI models, hosting plans or implementation code.

Reverse Social is a demographic-agnostic personal growth platform. The beta includes invited adult university students and middle-aged corporate professionals, 5–10 participants in total over 2–4 weeks, with free access. The MVP uses a generic habit engine rather than demographic-specific workflows or enterprise tenancy.

The deterministic backend owns permissions, scheduling, validation and progress. AI provides recommendations that require user approval. Privacy, data isolation, consent, no AI training on personal data and permanent deletion remain release requirements.

Key non-functional targets (PRD §7): standard actions within 2 seconds, AI plan generation within 30 seconds under normal beta conditions, at least 10 concurrent users, no loss of acknowledged check-ins or approved plans, responsive interfaces and WCAG 2.2 AA target. These are acceptance targets, not measured results.

## HLD-01 — System context and responsibility separation

**Status:** Approved.

```mermaid
flowchart LR
    U[Invited participant] --> F[React SPA on Vercel]
    F <-->|Authentication| A[Supabase Auth]
    F <-->|HTTPS REST| B[FastAPI on Railway]
    B -->|Verify identity| A
    B <-->|SQLAlchemy and asyncpg| D[(Supabase PostgreSQL)]
    B <-->|Structured recommendations| L[OpenAI API]
    S[APScheduler on Railway] <-->|Shared domain services and durable task tracking| D
    S -->|Email delivery| R[Resend]
    F -.->|Sanitised errors| M[Sentry]
    B -.->|Sanitised errors| M
```

The API and scheduler are separate runtime processes using the same backend codebase; the scheduler invokes shared application services rather than calling the API through HTTP. The diagram shows logical external interactions, not network/security configuration. Resend is the approved architectural choice pending Product confirmation of the email channel (CL-07).

| Component | Responsibility |
| --- | --- |
| Frontend | User interaction, responsive presentation and API integration |
| Backend | Business rules, authorisation, validation and workflow orchestration |
| Scheduler | Scheduled execution and background tasks using shared domain services |
| Database | Persistent state, integrity, transactions and historical records |

Rules:
- Frontend does not access application database tables directly.
- Supabase Auth establishes identity; FastAPI enforces application-level authorisation, eligibility and consent.
- AI cannot directly modify application state.
- Backend is the authoritative source of business logic; scheduler does not duplicate it.
- External integrations are isolated behind dedicated adapters.

**Traceability:** ADR-001–009, ADR-014–016, ADR-018, ADR-020; FR-01–38; NFR-01–08.

## HLD-02 — Backend module boundaries

**Status:** Approved.

| Module | Responsibility |
| --- | --- |
| Identity & Consent | User profiles, beta eligibility, consent and application identity |
| Goals & Habits | Goal management, habit lifecycle, tracking types and schedules |
| Planning | Plan recommendations, explicit user approval and version history |
| Check-ins | Completion records, partial progress, explanations and retrospective corrections |
| Progress & Capacity | Deterministic progress, establishment status and habit capacity |
| Weekly Reflection | Reflection responses and proposed plan adjustments |
| AI Integration | Provider adapter, prompt/context management, structured output validation and safety |
| Reminders | Reminder preferences, scheduling and email delivery |
| Privacy & Data Lifecycle | Account deletion and personal-data lifecycle |
| Beta Evaluation | Consented metrics and participant feedback |

These are logical modules in a modular monolith, not ten separate deployments. Each module owns its business logic and data-access operations; other modules interact through defined service interfaces. No module directly mutates data owned by another module. Shared PostgreSQL transactions may coordinate cross-module workflows. AI Integration returns recommendations; Planning owns approved plan changes.

**Traceability:** ADR-006, ADR-020; FR-01–38; PRD §11.

## HLD-03 — Internal application layers

**Status:** Approved.

```mermaid
flowchart TD
    A[API layer] --> S[Service layer]
    S --> D[Domain layer]
    S --> R[Repository layer]
    R --> P[(PostgreSQL)]
    S --> I[External integration adapters]
    I --> X[External providers]
    W[Scheduler] --> S
```

| Layer | Responsibility |
| --- | --- |
| API | HTTP endpoints, request/response validation, interface-level access checks |
| Service | Workflow orchestration and transaction coordination |
| Domain | Deterministic business rules, validation and calculations |
| Repository | Persistence operations and queries |
| Adapters | Encapsulated external API and provider interactions |

The diagram expresses dependency responsibilities: the service coordinates domain logic and persistence; the domain does not need to depend on a concrete database or external AI provider. Simple modules need not implement every layer. API endpoints remain lightweight; the scheduler invokes service-layer functions directly.

**Trade-off:** Some additional structure and boilerplate in exchange for independent testing, maintainability and infrastructure portability.

**Traceability:** ADR-001, ADR-003, ADR-006, ADR-014, ADR-020.

## HLD-04 — Internal communication and dependencies

**Status:** Approved.

| Interaction | Method |
| --- | --- |
| Frontend → Backend | Versioned REST over HTTPS, OpenAPI contracts |
| Backend module → Backend module | Synchronous Python service interfaces |
| Service → Database | Repository interfaces with SQLAlchemy and PostgreSQL |
| Backend → External providers | Dedicated SDK/API adapters |
| Scheduler → Backend services | Direct Python service calls |

- No internal message broker or event bus in the MVP.
- No circular module dependencies; detailed dependency graph and public interfaces are LLD deliverables.
- Cross-module workflows coordinate transactions where necessary.
- Slow external calls must not hold database transactions open.
- External failures must not corrupt application state.
- Shared utilities provide reusable technical functionality, not domain-specific business rules.

**Trade-off:** Synchronous runtime coupling is accepted in exchange for fewer moving parts, simpler debugging and transactions. This does not mean blocking the asynchronous HTTP runtime for I/O.

**Traceability:** ADR-001, ADR-003, ADR-006, ADR-008, ADR-014, ADR-020.

## HLD-05 — Core workflow data flows

**Status:** Approved.

### 5.1 Initial planning

```mermaid
sequenceDiagram
    actor U as User
    participant P as Planning
    participant AI as AI Integration
    participant DB as PostgreSQL
    U->>P: Submit onboarding inputs
    P->>AI: Request plan using permitted context
    AI-->>P: Structured, validated recommendations or failure
    P-->>U: Review recommendations / manual fallback
    U->>P: Approve or modify selected recommendations
    P->>P: Validate approval and business rules
    P->>DB: Persist approved plan
    DB-->>P: Commit succeeds
    P-->>U: Confirm saved plan
```

Access, eligibility and required consent are prerequisites to AI processing. AI output remains advisory; deterministic validation occurs before applying accepted changes. Rejection does not modify the current plan.

### 5.2 Daily check-in

User → Check-ins → validate scheduled target and recorded effort → persist completion record → Progress & Capacity recalculates affected progress → dashboard.

Corrections are limited to the approved seven-day retrospective window and update existing credit rather than creating duplicate credit. Historical target definitions are preserved. An acknowledgement is returned only after the required persistence succeeds.

### 5.3 Weekly reflection

User reflection + permitted check-in context → Weekly Reflection → AI Integration → proposed individual adjustments → user accepts, modifies or rejects → Planning validates and records a new plan version when approved.

Reflection is optional. Skipping or rejecting suggestions leaves the plan intact. Manual and approved prospective changes take effect on the next local day. Original targets and historic records are retained. Exact handling of midweek flexible-target changes remains CL-02.

### 5.4 Scheduled reminders

APScheduler → Reminders → user preferences and pending habits → deduplication check → Resend → delivery status.

One consolidated daily reminder at the selected local time and one weekly reflection reminder when enabled. Respect disable/reschedule preferences and supportive, privacy-preserving message content. CL-07 remains open for Product approval of the delivery channel and exact weekly timing controls.

### 5.5 Weekly progress evaluation

APScheduler → Progress & Capacity → evaluate qualifying weeks → update establishment status and capacity.

Use deterministic PRD §6 rules: local Monday–Sunday weeks, proportional credit bounded per target, exclusion of paused or unscheduled targets, and no cross-target compensation. Established requires at least 80% habit target achievement in each of four consecutive qualifying weeks; two consecutive weeks below 80% trigger Needs attention for established habits. Capacity unlocks follow qualifying, non-overlapping two-week periods of at least 80% overall completion. First incomplete weeks do not qualify. The user may override recommended capacity after a supportive warning.

Dashboard correctness must not depend on scheduler availability; detailed design must reconcile on-demand progress with persisted periodic evaluations and ensure recovery/recalculation without duplicate unlocks. CL-01–05 must be resolved before implementing the affected rules.

Optional journal acknowledgement follows ADR-016: local file selection with no evidence upload or retention, **subject to Product approval** of the change from FR-21. Self-reported completion remains available; evidence content is excluded from AI and telemetry.

**Guarantees:** AI failures leave manual planning and existing check-ins available; explicit user approval precedes changes; history is preserved; corrections recalculate affected progress; scheduled tasks are recoverable and idempotent.

**Traceability:** FR-02–32, FR-35–37; PRD §6; ADR-006–008, ADR-015–016.

## HLD-06 — Deployment topology

**Status:** Approved.

| Platform | Deployed component |
| --- | --- |
| Vercel | Static React frontend |
| Railway — Service 1 | Containerised FastAPI application |
| Railway — Service 2 | Dedicated APScheduler runtime using the same backend codebase |
| Supabase | PostgreSQL and managed authentication |
| OpenAI | AI model API |
| Resend | Email delivery, pending Product clarification |
| Sentry | Sanitised error monitoring |

| Environment | Purpose |
| --- | --- |
| Development | Local development and testing |
| Staging | Isolated integration and release testing |
| Production | Live beta participants |

- Development/staging credentials and data are isolated from production.
- Staging uses synthetic test data; it need not run continuously.
- Database migrations run once per release, not concurrently from each runtime instance.
- Only one active scheduler instance during MVP; database-backed task tracking and deduplication are still required.
- GitHub Actions quality gates and native deployment integrations follow ADR-019.
- Exact resource allocation, hosting plans, cost, regions, networking, backup and rollback processes remain detailed design work.

**Traceability:** ADR-008–011, ADR-018–020; NFR-01–04.

## HLD-07 — Failure handling and resilience

**Status:** Approved.

| Failure scenario | Expected behaviour |
| --- | --- |
| OpenAI unavailable | Bounded retry or manual planning; preserve approved plans and existing core workflows |
| Database unavailable | Recoverable error; never falsely confirm a committed write |
| Scheduler interrupted | Recover pending work after restart; avoid duplicate side effects |
| Email delivery fails | Bounded retries; do not block the core application |
| Network interruption | Safe retry of mutations without duplicate records or duplicated plan approvals |
| Authentication expires | Refresh session or require reauthentication |
| Sentry unavailable | Normal application operation continues |

Use explicit timeouts, bounded retries, atomic critical writes and idempotent treatment of check-ins, plan approvals and scheduled operations. Gracefully degrade external integrations. Logs and error responses exclude sensitive personal information; journal evidence, personal goals, reflections, AI prompts and auth tokens must never be logged.

Deduplication across external delivery failures requires explicit handling of ambiguous provider responses; exactly-once email delivery is not assumed. Specific retry policy, timeout budgets, job recovery semantics and backup/restore verification remain outstanding.

**Traceability:** ADR-003, ADR-006–008, ADR-015, ADR-018; FR-15, FR-33–37; NFR-01–04.

## HLD-08 — Scalability strategy

**Status:** Approved.

| Component | Approach |
| --- | --- |
| Frontend | CDN-based static delivery |
| FastAPI | Stateless application instances; horizontal scaling when needed |
| PostgreSQL | Query optimisation, indexing and connection pooling before increasing resources |
| Scheduler | Single active instance initially; distributed execution only when workload warrants it |
| AI integration | Rate limits, token budgets and concurrency controls |

Monitor measured latency, database usage, task backlog, AI failures and costs before changing infrastructure. Scale API replicas independently from the singleton scheduler. Exact thresholds and resource budgets remain part of infrastructure and load-testing design.

**Deferred:** microservices, Redis caching, distributed message queues, Kubernetes and database sharding. Reconsider only in response to measured operational or performance constraints.

**Traceability:** ADR-001–003, ADR-007–011, ADR-020; NFR-01, NFR-02, NFR-07.

## Outstanding detailed design and product dependencies

The HLD is approved, but it does not establish implementation readiness.

| Item | Remaining specification or decision |
| --- | --- |
| Database design (next) | ER diagram, tables, ownership/FKs, constraints, indexes, effective-dated plan/target history, transaction boundaries |
| Authentication | Invitation, session lifecycle, token verification, consent, access controls and identity deletion |
| LLD | Domain interfaces, dependency graph, state transitions, deterministic business rules and cross-module transactions |
| API contracts | Endpoints, schemas, validation, errors, versioning, authorisation and idempotency |
| AI | Context selection, prompt/output contracts, safety, model evaluation and selection, fallback, token budgets, provider data handling |
| Background tasks | Local-time/DST handling, durable task identity, singleton/recovery policy, deduplication, retry and delivery status |
| Security and privacy | Threat modelling, least privilege, user isolation, retention, deletion including external processors/backups, telemetry controls |
| Infrastructure | Environment configuration, sizing, cost and provider eligibility, secrets, migrations, rollback, backup/restore |
| Testing | Traceability, reliability, load, accessibility, isolation, privacy and AI evaluation acceptance tests |
| Architecture review | Verify alignment with PRD and ADRs before implementation |

**Product clarification register (PRD v1.1):** CL-01–06 cover binary partial credit, flexible weekly target changes, no-target weeks/re-establishment, capacity overrides/paused habits, retrospective changes/timezones, goal–habit linkage and archiving; CL-07 reminder channel and timing; CL-08 consent-aware metric methodology; CL-09 evidence handling and deletion. Resolve affected clarifications with Product & Requirements, not by silently choosing new rules. The beta participant split and operational definition of middle-aged also remain open.

**Conditional ADRs:** ADR-007 (OpenAI) requires privacy and model verification; ADR-015 (Resend email) requires Product confirmation of CL-07; ADR-016 (local journal acknowledgement) requires Product confirmation of FR-21/CL-09. Provider pricing, no-training arrangements, retention, deletion, hosting eligibility and backup guarantees have not been independently verified by this HLD.

## Approval record

| ID | Approved section | Status |
| --- | --- | --- |
| HLD-01 | System context and responsibilities | Approved |
| HLD-02 | Backend module boundaries | Approved |
| HLD-03 | Internal application layers | Approved |
| HLD-04 | Communication and dependencies | Approved |
| HLD-05 | Core workflow data flows | Approved |
| HLD-06 | Deployment topology | Approved |
| HLD-07 | Failure handling and resilience | Approved |
| HLD-08 | Scalability strategy | Approved |

All approvals were recorded in the System Architecture discussion. This document consolidates those decisions, provides explanatory diagrams and preserves unresolved dependencies; no new stack choices or functional scope changes are made.

**Next milestone:** Database design, starting with conceptual entities and ownership, followed by relational schema and ER diagram. Commit this HLD to GitHub before advancing.
