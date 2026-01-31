# Architectural Decision Records (ADRs)

This directory contains Architectural Decision Records documenting significant decisions made by the Open Construct Foundation.

## What is an ADR?

An Architectural Decision Record (ADR) is a document that captures an important decision made along with its context and consequences. ADRs help current and future stakeholders understand:

- Why certain decisions were made
- What alternatives were considered
- What trade-offs were accepted

## ADR Index

| ADR                                             | Title                             | Status   | Date       |
| ----------------------------------------------- | --------------------------------- | -------- | ---------- |
| [ADR-0001](./ADR-0001-documentation-license.md) | Documentation License (CC BY 4.0) | Accepted | 2026-01-30 |
| [ADR-0002](./ADR-0002-software-license.md)      | Software License (Apache 2.0)     | Accepted | 2026-01-30 |
| [ADR-0003](./ADR-0003-cdk-terrain-license.md)   | CDK Terrain License (MPL 2.0)     | Accepted | 2026-01-30 |

## ADR Statuses

- **Proposed:** Under discussion, not yet decided
- **Accepted:** Decision has been made and is in effect
- **Deprecated:** Decision has been superseded by a newer ADR
- **Rejected:** Decision was considered but not adopted

## Creating a New ADR

1. Copy the template below
2. Use the next sequential number (e.g., `ADR-0004-descriptive-name.md`)
3. Fill in all sections
4. Submit a pull request for review
5. Once approved by the board, update status to "Accepted"

## ADR Template

```markdown
# ADR-XXXX: Title

## Status

Proposed | Accepted | Deprecated | Rejected

## Date

YYYY-MM-DD

## Context

What is the issue that we're seeing that is motivating this decision or change?

## Decision

What is the change that we're proposing and/or doing?

## Rationale

Why is this decision being made? What alternatives were considered?

## Consequences

What becomes easier or more difficult to do because of this change?

## References

Links to relevant resources, discussions, or related ADRs.
```

## References

- [ADR GitHub Organization](https://adr.github.io/)
- [Michael Nygard's ADR Article](https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions)
