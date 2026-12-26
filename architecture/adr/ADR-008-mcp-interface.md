# ADR-008: MCP as the agent interface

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

The first consumers are Kiro and Crew Bots. Others may follow, so the interface shouldn't depend on one product. Custom MCP servers may need approval in our Kiro setup.

## Options

| Option | Pros | Cons |
|---|---|---|
| MCP over HTTPS | Supported by Kiro and other agents; tools are self-describing; managed endpoint available | Evolving standard; its own security considerations |
| Plain HTTP API | Stable and familiar | Every agent needs a custom integration |
| Files in each workspace | No service | No central access control or audit |
| Kiro-specific integration only | Quick for the first users | Ties the Hub to one product |

## Decision and rationale

Offer the Hub through MCP over HTTPS, with AgentCore Gateway as the entry point. Treat it as an access layer, with no knowledge or business logic that exists only there. Discovery uses a short steering file and, if the organization requires it, the approved MCP registry.

## Consequences

- Tokens must be issued for the Hub and must not be forwarded to other services.

## Follow-ups

- Confirm that a custom MCP server is allowed.
- Test with both Kiro and Crew Bots.
