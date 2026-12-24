# ADR-006 — AI integration architecture

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

AI is limited to onboarding, plan generation/refinement and weekly reflection; deterministic code controls changes and permissions. (FR-12–16, FR-22–24, FR-35–37)

## Decision

Direct LLM SDK + internal provider-adapter/service layer.

## Alternatives considered

- **LangChain:** Useful orchestration abstractions for more complex pipelines; adds dependency and debugging overhead for these bounded workflows.
- **Multi-agent framework:** Potential value for autonomous specialised tasks, but unnecessary coordination, calls and failure modes for the MVP.

## Selection rationale

1. Bounded workflows do not need autonomous agents.
2. Structured output validation and centralised error/safety handling keep control in the application.
3. A provider adapter reduces vendor coupling while keeping implementation and token overhead low.

## Trade-offs and consequences

The team owns prompt/version management, retries, context preparation, output validation and safeguards. No AI result may directly write active plans; use explicit user approval and deterministic validation.

## Follow-up and verification

Define contracts and failure modes with AI workstream, minimise sensitive context, preserve manual fallback, evaluate quality and safety. No RAG/vector store or agent framework selected.
