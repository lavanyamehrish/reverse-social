# Reverse Social — Approved Architecture Decision Records

**Baseline:** Architecture decisions 001–020  
**Requirements:** PRD v1.1 (expanded beta audience)  
**Prepared:** 2026-12-25  
**Owner:** System Architecture

## Scope and status

All 20 technology and architecture selections were approved in the System Architecture discussion. ADR-007 is conditional on privacy verification and model evaluation; ADR-015 and ADR-016 are architecture-approved but require Product & Requirements confirmation before the affected behaviour is implemented. Approval is not evidence of technical verification, implementation or release readiness.

The current source of functional requirements is PRD v1.1, repository path `docs/requirements/PRD-v1.md`. It expands beta eligibility from university students to invited adults from both university students and middle-aged corporate working professionals. The pilot remains 5–10 participants total, across both groups, over 2–4 weeks, free to participants. The participant split and recruitment definition of middle-aged remain open. The architecture is demographic-agnostic: no student-only roles, employer accounts, enterprise tenancy or separate habit engines.

The MVP's core loop remains goals → AI-recommended, user-approved plan → daily check-in → optional weekly reflection → progress → user-approved adjustments. No out-of-scope features are reinstated.

Architecture decisions do not amend the PRD. Provider capabilities, prices, retention and deletion terms are unverified in this decision record; exact versions, budgets, models and deployment configuration remain to be decided. Comparisons are qualitative design judgments, not benchmark or pricing results.

## Decision register

| ADR | Area | Approved selection | Status |
| --- | --- | --- | --- |
| [ADR-001](ADR-001-backend-framework.md) | Backend framework | Python + FastAPI | Approved |
| [ADR-002](ADR-002-database-selection.md) | Database selection | PostgreSQL | Approved |
| [ADR-003](ADR-003-orm-and-migrations.md) | ORM and migrations | SQLAlchemy 2.0 + Alembic + asyncpg | Approved |
| [ADR-004](ADR-004-frontend-technology.md) | Frontend technology | React + TypeScript + Vite | Approved |
| [ADR-005](ADR-005-authentication-authorisation.md) | Authentication and authorisation | Supabase Auth + FastAPI application-level authorisation | Approved |
| [ADR-006](ADR-006-ai-integration.md) | AI integration architecture | Direct LLM SDK + internal provider-adapter/service layer | Approved |
| [ADR-007](ADR-007-llm-provider.md) | LLM provider | OpenAI API as initial provider | Approved — conditional on privacy verification and model evaluation |
| [ADR-008](ADR-008-background-task-scheduling.md) | Background task scheduling | APScheduler + PostgreSQL-backed task tracking | Approved |
| [ADR-009](ADR-009-database-hosting.md) | Database hosting | Supabase managed PostgreSQL | Approved |
| [ADR-010](ADR-010-backend-deployment.md) | Backend deployment | Railway + Docker | Approved |
| [ADR-011](ADR-011-frontend-hosting.md) | Frontend hosting | Vercel | Approved |
| [ADR-012](ADR-012-frontend-styling.md) | Frontend styling and components | Tailwind CSS + shadcn/ui | Approved |
| [ADR-013](ADR-013-frontend-state-management.md) | Frontend state management | TanStack Query + React state/Context | Approved |
| [ADR-014](ADR-014-api-architecture.md) | API architecture | REST + OpenAPI; versioned JSON endpoints under /api/v1/ | Approved |
| [ADR-015](ADR-015-reminder-delivery.md) | Reminder delivery | Email via Resend | Approved by Architecture — Product confirmation required (CL-07) |
| [ADR-016](ADR-016-journal-evidence-handling.md) | Journal evidence handling | Client-side acknowledgement via local file selection, not server upload | Approved by Architecture — Product confirmation required (FR-21 / CL-09) |
| [ADR-017](ADR-017-testing-frameworks.md) | Testing frameworks | Pytest + HTTPX; Vitest + React Testing Library; Playwright | Approved |
| [ADR-018](ADR-018-logging-monitoring.md) | Logging and monitoring | Structured backend logging + Sentry; Railway/Vercel infrastructure logs | Approved |
| [ADR-019](ADR-019-ci-cd.md) | CI/CD pipeline | GitHub Actions + Railway/Vercel native deployment integrations | Approved |
| [ADR-020](ADR-020-architecture-pattern.md) | Architecture pattern | Modular monolith with a dedicated scheduler runtime sharing the backend codebase | Approved |

See [technology-stack.md](../technology-stack.md) for context, release gates, dependencies and next milestones.

## Open dependencies and verification register

| Item | Required resolution | Owner/workstream |
| --- | --- | --- |
| PRD CL-01–06 | Binary partial credit; midweek flexible targets; zero-target weeks and re-establishment; paused/override capacity; retrospective corrections and timezone history; goal/habit linkage and archival | Product & Requirements, Architecture |
| PRD CL-07 / ADR-015 | Formally adopt email channel and define weekly timing controls | Product & Requirements |
| PRD CL-08 | Consent-aware metric denominators, baseline/exit questions, handling of dropouts and unanswered responses | Product & Requirements, Testing |
| PRD CL-09 / ADR-016 | Confirm local selection instead of upload; formats, cancellation/failure, exclusion of evidence from transmission/retention | Product & Requirements, Architecture, Testing |
| PRD §2.1 | Recruitment split and operational definition of middle-aged; no new product features implied | Product & Requirements |
| ADR-005, 007, 009, 010, 011, 015, 018 | Verify provider terms, permitted usage, current pricing, region/access, privacy, retention and deletion; verify OpenAI no-training arrangements and selected API settings before personal data use | Architecture, AI |
| Model selection (ADR-007) | Quality, safety, latency, cost and privacy evaluation; select model and token budgets after evidence | AI, Architecture |
| Data lifecycle | Verify permanent account deletion across database, identity, logs, backups and external processing; define recovery and retention controls | Architecture, Testing |
| HLD/LLD/API | Define module boundaries, schema, API contracts, security model, scheduler semantics and transactional behaviour | Architecture |
| Infrastructure/CI | Confirm resource plan, cost budget, secrets, migration, release and rollback process | Architecture, Testing |
| Acceptance | Demonstrate PRD functional and non-functional criteria with tests before inviting participants | Testing, Product & Requirements |

CL-07 and CL-09 remain open in the reviewed PRD v1.1. Do not treat architecture approval as a Product decision. If a provider cannot satisfy privacy or reliability requirements, reconsider the relevant ADR rather than weakening the PRD.

## Remaining architecture milestones

1. Commit the approved ADR documentation to the project repository.
2. High-Level Design (HLD) and component/module boundaries.
3. Database design and ER diagram.
4. Low-Level Design (LLD) and API specifications.
5. Security/privacy architecture and infrastructure/cost estimation.
6. Architecture review and approval; implement only where relevant requirements are sufficiently clear.

## Decision governance

ADRs record the approved choices and their rationale. Significant changes should be proposed in a new ADR referencing the superseded decision, with explicit approval and traceability to the current PRD. Keep the index and technology summary synchronised. Never silently alter functional scope. GitHub is the source of truth.
