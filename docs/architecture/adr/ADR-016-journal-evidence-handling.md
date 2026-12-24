# ADR-016 — Journal evidence handling

**Status:** Approved by Architecture — Product confirmation required (FR-21 / CL-09)  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

Optional journaling acknowledgement must not expose, retain or AI-process evidence; self-report remains available. (FR-04, FR-20–21, FR-36; CL-09)

## Decision

Client-side acknowledgement via local file selection, not server upload.

## Alternatives considered

- **Temporary backend processing:** Permits an actual upload but introduces sensitive bytes in network, request handling, temp files and logs.
- **Temporary cloud storage:** Adds storage, credentials, deletion verification and accidental-retention risk.

## Selection rationale

1. Journal content never needs to leave the user's device.
2. No evidence storage or server-side file processing is required.
3. Minimises breach exposure and operational deletion burden for evidence.

## Trade-offs and consequences

Browser validates permitted file types locally, user confirms completion, backend receives only completion and acknowledgement method, and file reference is released. This is self-reported acknowledgement, not verified proof. Do not transmit file bytes, names or evidence metadata to APIs, logs, analytics or AI. No permanent browser storage of evidence.

## Follow-up and verification

PRD FR-21 still specifies upload: Product must explicitly accept local selection and revise FR-20/21 and CL-09 as appropriate. Define allowed formats, cancellation/failure and tests demonstrating zero evidence transmission or retention.
