# ADR-003: Typed pages with authority and implementation state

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

Our documents mix rules, decisions, habits and plans. An agent that reads them all as equally binding fails in two ways: it breaks a rule it took for a suggestion, or it refuses to question a habit it took for a rule. We need accurate knowledge of today's system without freezing tomorrow's design.

## Options

| Option | Pros | Cons |
|---|---|---|
| Typed pages with a small header | Agents and people can tell what is binding and what is real; checks can be automated | Labels need maintenance and can be wrong |
| Free-form Markdown | No new habits | Repeats today's problem |
| Formal knowledge graph | Precise relationships | Heavy to design and maintain; hard for engineers to read |

## Decision and rationale

The **unit of knowledge** is a statement together with its conditions and exceptions, which stays correct when read alone. A page groups statements that share the same authority, implementation state, scope and owner.

Use a small set of page types as writing templates, and one shared header:

| Page type | Answers |
|---|---|
| Requirement | What must be true? |
| Concept | What does this mean, and why? |
| Capability | What can we offer, within what limits? |
| Repository profile | What is this repository for, and how is its code organized? |
| Control | What does this restriction protect? |
| Decision | Why did we choose this? |
| Team boundary | Who owns what? |
| Guide | How do I do this? |
| Code page | What does this do, when should we use it, and what are its limits? |

**Authority** and **implementation state** are separate fields, because a decision can be approved and not yet built. The header also carries origin, scope, owner and last-verified date. A commit identifies the text. These fields say whether it applies now.

Relationships are links between pages, not a separate database. Pages are written as facts with reasons, not as orders. Only requirements use *must*.

## Consequences

- The page types are a starting set and will change after the first 10–15 pages. A drafting agent proposes the type, so contributors don't need to learn it.
- A rule and its exceptions stay together, in the original wording where possible. The approver compares a derived page with its source.
- A replacement and the withdrawal of the old page are approved in the same change.
- An overdue page stays available and labeled. It isn't removed automatically.
- A decision page must make clear which options were rejected.
- "Unknown" and "disputed" are valid content. A person sets them, because search doesn't detect conflicts.
- Status must travel with every retrieved passage. See HLD section 4.1.

## Follow-ups

- Test whether agents respect requirements while still proposing alternatives to conventions.
- The exact header schema belongs in the LLD.

## History

- v0.5: added the unit of knowledge, replacement and overdue rules, and moved the page type table here from the HLD.
- v0.4: previous text in `archive/v0.4/adr`.
