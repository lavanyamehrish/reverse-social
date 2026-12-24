# ADR-012 — Frontend styling and components

**Status:** Approved  
**Requirements baseline:** PRD v1.1  
**Decision source:** Approved System Architecture discussion

## Context

A distinctive, consistent, responsive UI must support accessible core workflows without unnecessary engagement mechanics. (NFR-05–06; PRD §1.4)

## Decision

Tailwind CSS + shadcn/ui.

## Alternatives considered

- **Material UI:** Comprehensive component ecosystem; stronger default visual conventions can require additional customisation.
- **Custom CSS:** Direct control but more repeated styling and component implementation effort.

## Selection rationale

1. Reusable components and utilities reduce development work.
2. Flexible design supports a distinctive identity.
3. Owning component source supports consistent long-term customisation.

## Trade-offs and consequences

Copied component code becomes team-maintained; accessible primitives do not guarantee WCAG compliance. Avoid colour-only state indicators.

## Follow-up and verification

Define design tokens, component conventions, keyboard/focus and contrast tests; validate WCAG 2.2 AA core workflows.
