# ADR-005: Return passages and full pages, not generated answers

| | |
|---|---|
| **Status** | Proposed |
| **Date** | 2026-12-26, revised 2026-12-27 for HLD v0.5 |
| **Author** | Anonymous |
| **Project issue** | Not created yet |
| **Deciders** | To be named |
| **Track** | B, Internal Tool (proposed, to confirm) |
| **HLD** | [Vesper Knowledge Hub](../HLD-vesper-knowledge-hub.md) |

## Context

The consumers are agents that already include a language model. The Hub could return an answer written by a second model, or the source passages. A confident statement with no visible basis is hard for an agent or engineer to check.

## Options

| Option | Pros | Cons |
|---|---|---|
| Return passages with source and status | Traceable; fewer components; lower cost; gaps stay visible | Agent must interpret the passages; may use more of its context |
| Return a generated answer | Short and convenient | A second place to invent facts; hides gaps and conflicts; another model to approve |
| Offer both | Flexible | Two behaviors to secure and test |

## Decision and rationale

Return passages from search, and the complete current page on request. Both carry page, commit, authority, state, scope and last-verified date. The interface is read-only.

A passage helps an agent *find* knowledge. Before acting on a requirement or decision, the agent reads the whole page, because a passage can miss an exception. The page comes through the Hub's own endpoint, so a consumer without GitHub access gets the same context.

## Consequences

- Search may return weak matches, or only one of two conflicting pages. The agent must judge whether the evidence answers the question and say so when it doesn't.
- Any score returned is search relevance, not confidence.
- Known conflicts are marked in the source page. Search doesn't detect them.
- Page links back to GitHub serve traceability, not access. Published pages must be understandable without opening them.
- Knowledge changes go through GitHub, never through the query interface.

## Follow-ups

- Verify that labels are returned with every passage.
- Choose the page-reading mechanism in the LLD. The Gateway's built-in connector doesn't offer it, and a temporary download link outside the Gateway isn't acceptable.
- Set result-size limits and measure token use.

## History

- v0.5: added full-page reading through the Hub, and removed three promises that search doesn't keep.
- v0.4: previous text in `archive/v0.4/adr`.
