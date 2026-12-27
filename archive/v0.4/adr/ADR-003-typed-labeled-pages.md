# ADR-003: Typed pages with authority and implementation state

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

Our documents mix rules, decisions, habits and plans. An agent that reads them all as equally binding fails in two ways: it breaks a rule it took for a suggestion, or it refuses to question a habit it took for a rule. We need accurate knowledge of today's system without freezing tomorrow's design.

## Options

| Option | Pros | Cons |
|---|---|---|
| Typed pages with a small header | Agents and people can tell what is binding and what is real; checks can be automated | Labels need maintenance and can be wrong |
| Free-form Markdown | No new habits | Repeats today's problem |
| Formal knowledge graph | Precise relationships | Heavy to design and maintain; hard for engineers to read |

## Decision and rationale

Use a small set of page types and one shared header. **Authority** and **implementation state** are separate fields, because a decision can be approved and not yet built. Relationships are links between pages, not a separate database. Pages are written as facts with reasons, not as orders. Only requirements use *must*.

## Consequences

- The page types in the HLD are a starting set and will change after the first 10–15 pages.
- "Unknown" and "disputed" are valid content.
- Status must travel with every retrieved passage. See HLD section 4.1.

## Follow-ups

- Test whether agents respect requirements while still proposing alternatives to conventions.
- The exact header schema belongs in the LLD.
