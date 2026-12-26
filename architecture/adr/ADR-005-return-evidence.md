# ADR-005: Return passages, not generated answers

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-26 |
| **Author** | Anonymous |
| **Project issue** | Not created yet |
| **Deciders** | To be named |
| **Track** | B, Internal Tool (proposed, to confirm) |
| **HLD** | [Vesper Knowledge Hub](../HLD-vesper-knowledge-hub.md) |

## Context

The consumers are agents that already include a language model. The Hub could return an answer written by a second model, or the source passages. Our most damaging errors come from confident statements with no visible basis.

## Options

| Option | Pros | Cons |
|---|---|---|
| Return passages with source and status | Traceable; fewer components; lower cost; gaps stay visible | Agent must interpret the passages; may use more of its context |
| Return a generated answer | Short and convenient | A second place to invent facts; hides gaps and conflicts; another model to approve |
| Offer both | Flexible | Two behaviors to secure and test |

## Decision and rationale

Return passages. Each one includes page, commit, type, authority, state and last-verified date. The interface is read-only. No numeric confidence score is returned, because it would suggest a precision we can't support.

## Consequences

- Conflicting pages are both returned and marked as disputed.
- Missing knowledge produces no result, not a guess.
- Knowledge changes go through GitHub, never through the query interface.

## Follow-ups

- Verify that metadata is returned with every passage.
- Set result-size limits and measure token use.
