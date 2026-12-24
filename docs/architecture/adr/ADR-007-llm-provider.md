# ADR-007 — LLM provider

**Status:** Approved — conditional on privacy verification and model evaluation  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Personalised recommendations require conversation, structured output, predictable latency, privacy and manageable usage cost. (FR-12–16, FR-22–24, FR-35–37; NFR-02)

## Decision

OpenAI API as initial provider.

## Alternatives considered

- **Anthropic:** Viable reasoning and conversational models; quality, latency, cost and privacy need comparative evaluation.
- **Google Gemini:** Viable multimodal and structured generation; no demonstrated need for additional capabilities in MVP.

## Selection rationale

1. Structured-output workflows fit the planned Python/Pydantic validation.
2. Direct Python SDK fits the approved service layer.
3. Model tiers can be evaluated for recommendation quality, safety, latency and cost without changing the application contract.

## Trade-offs and consequences

Recurring token costs, provider availability and privacy risks remain. ChatGPT subscription does not establish API entitlement. No model is selected and comparative benchmark results have not been produced.

## Follow-up and verification

Verify no-training arrangement, retention and deletion across selected API features/settings before personal data use; test model quality, safety, latency, usage budgets and failures; no journal content is sent. If requirements cannot be met, revisit the provider decision.
