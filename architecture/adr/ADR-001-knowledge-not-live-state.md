# ADR-001: Store knowledge, not live state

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

Agents already have, or can be given, GitHub and AWS tools that show current code, settings and resources. What those tools can't show is what the pieces mean together and why they exist. If the Hub also copied live state, agents would receive two answers to the same question, and the copy would be the older one.

## Options

| Option | Pros | Cons |
|---|---|---|
| Knowledge only | Clear boundary; small, stable content; slower change makes freshness achievable | Agents need two sources and guidance on which to use |
| Knowledge plus copied code and settings | One place to ask | Duplicates existing tools; stale copies look authoritative; larger and more sensitive index |
| No Hub, live tools only | Nothing to build | Doesn't supply unwritten rationale, which is the actual problem |

## Decision and rationale

Store knowledge only. The test is: *can an agent read this reliably from the system that owns it?* If so, the Hub links to it. If not, the Hub writes it down. A page explains why a ruleset exists and where version pins are set. GitHub supplies the current rule and version.

## Consequences

- Pages point to where live details can be checked.
- The orientation text (ADR-008) explains when to use the Hub and when to use live tools.
- An agent without access to the live system says which details it couldn't check.
- What a release or decision has fixed may be described, with the release named. What moves, such as main, pins, settings and deployments, is only referenced. See ADR-009.

## Follow-ups

- Validate that agents do switch to live tools for current details.

## History

- v0.5: the previous test ("did someone decide it, or did a system run?") failed its own example, because a ruleset setting is also a decision. The exception for extracted dependencies was removed.
- v0.4: previous text in `archive/v0.4/adr`.
