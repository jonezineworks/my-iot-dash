---
name: architecture-decision-records
description: "Write and maintain concise Architecture Decision Records (ADRs) with context, alternatives, and consequences."
disable-model-invocation: true
---
# Architecture Decision Records (ADRs)

High-density ADR template and lifecycle rules. For extended examples, read targeted slices of `references/full-guide.md`.

## Naming & Lifecycle
- Location: `docs/architecture/adrs/NNNN-kebab-case-title.md` (zero-padded sequential number).
- Status values: `Proposed` | `Accepted` | `Deprecated` | `Superseded by ADR-XXXX`.
- Never rewrite history in an accepted ADR—create a new superseding ADR and link both directions.

## Template
```markdown
# ADR-NNNN: <Short Decision Title>

- **Status:** Proposed | Accepted | Deprecated | Superseded by ADR-XXXX
- **Date:** YYYY-MM-DD
- **Decision Makers:** <names/roles>

## Context
<2–4 sentences: technical/business forces, constraints, and why a decision is needed now.>

## Decision
<Clear, active-voice statement of what we will do.>

## Consequences
- **Positive:** <benefits>
- **Negative / Trade-offs:** <costs, complexity, operational burden>
- **Risks & Mitigations:** <failure modes and rollback/mitigation path>

## Alternatives Considered
| Option | Pros | Cons | Why Rejected |
| :--- | :--- | :--- | :--- |
| Option A | ... | ... | ... |
```
