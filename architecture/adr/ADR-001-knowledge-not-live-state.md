# ADR-001: Store knowledge, not live state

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

Agents already have, or can be given, GitHub and AWS tools that show current code, settings and resources. What those tools can't show is what the pieces mean together and why they exist. If the Hub also copied live state, agents would receive two answers to the same question, and the copy would be the older one.

## Options

| Option | Pros | Cons |
|---|---|---|
| Knowledge only | Clear boundary; small, stable content; slower change makes freshness achievable | Agents need two sources and guidance on which to use |
| Knowledge plus copied code and settings | One place to ask | Duplicates existing tools; stale copies look authoritative; larger and more sensitive index |
| No Hub, live tools only | Nothing to build | Doesn't supply unwritten rationale, which is the actual problem |

## Decision and rationale

Store knowledge only. The test is: *does this change because someone decided it, or because a system ran?* A page explains why a ruleset exists and where version pins are set. GitHub supplies the current rule and version.

## Consequences

- Pages point to where live details can be checked.
- The steering file must explain when to use the Hub and when to use live tools.
- Known code dependencies are the one exception, because they answer a cross-repository question no existing tool answers directly. See ADR-009.

## Follow-ups

- Validate that agents do switch to live tools for current details.
