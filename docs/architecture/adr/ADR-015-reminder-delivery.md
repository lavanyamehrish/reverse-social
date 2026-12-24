# ADR-015 — Reminder delivery

**Status:** Approved by Architecture — Product confirmation required (CL-07)  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

One consolidated daily reminder and one weekly reflection reminder, with user-controlled local timing. (FR-30–32; CL-07)

## Decision

Email via Resend.

## Alternatives considered

- **Web push:** More immediate, but browser/device support and notification permissions add friction.
- **SMS:** Broad reach and immediacy; requires phone numbers and per-message charges.

## Selection rationale

1. Simple API integration with the scheduled task runtime.
2. Works on multiple devices without app installation or browser push permission.
3. Expected low usage at pilot scale avoids extra delivery infrastructure.

## Trade-offs and consequences

Email may be overlooked. Use supportive wording; avoid sensitive habit details, respect disable/reschedule preferences, deduplicate and handle failures. Sender address, delivery and recipient identifiers involve an external processor.

## Follow-up and verification

Product & Requirements must formally confirm email channel and weekly timing under CL-07. Verify Resend pricing, domain verification, provider privacy and retention; design delivery retries and opt-out behaviour.
