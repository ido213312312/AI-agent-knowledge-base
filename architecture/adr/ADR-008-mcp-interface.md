# ADR-008: MCP as the agent interface, with a client-neutral orientation text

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

Consumers include Kiro IDE, Kiro CLI, Kiro Crew and cloud-hosted agents, so the interface can't depend on one product. An agent also can't search for a rule it doesn't know exists. Custom MCP servers may need approval in our Kiro setup.

## Options

| Option | Pros | Cons |
|---|---|---|
| MCP over HTTPS | Supported by Kiro and other agents; tools are self-describing; managed endpoint available | Evolving standard; its own security considerations |
| Plain HTTP API | Stable and familiar | Every agent needs a custom integration |
| Files in each workspace | No service | No central access control or audit |
| Kiro-specific integration only | Quick for the first users | Ties the Hub to one product |

## Decision and rationale

Offer the Hub through MCP over HTTPS, with AgentCore Gateway as the entry point. Treat it as an access layer, with no knowledge or business logic that exists only there.

Every agent starts with a short **orientation text**: the few critical rules, a compact topic map, when to use the Hub or live tools, and what to do without an answer. It is one approved page, delivered in two ways:

- as MCP instructions from the Gateway, limited to 2,048 characters, which clients may ignore;
- through each environment's own mechanism, such as Kiro steering or a cloud agent's configuration.

## Consequences

- Tokens must be issued for the Hub and must not be forwarded to other services.
- The orientation text guides agents. It isn't a security control, and rules that must hold are enforced elsewhere.
- It contains no knowledge of its own. Its rules come from requirement pages.
- Copies sit in each environment, outside the Gateway's control. Security approves its content, and nothing that might need urgent withdrawal belongs in it.
- Each environment's owner is responsible for loading it.
- Joining takes an approved identity, one endpoint and this text.

## Follow-ups

- Confirm that a custom MCP server is allowed in each client.
- Test each Kiro client, and whether it uses MCP instructions.
- Test one agent outside a workstation.

## History

- v0.5: replaced the Kiro steering file with a client-neutral orientation text.
- v0.4: previous text in `archive/v0.4/adr`.
