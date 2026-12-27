# ADR-006: Single audience with approved callers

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

Repository permissions don't follow content into an index. Without a deliberate access model, the Hub would become a way around them. Today Kiro and Crew Bots run locally as the engineer. Cloud-hosted and autonomous agents are also intended consumers, and they have no signed-in user. Microsoft Entra ID is the existing identity provider and already signs users in to Kiro.

## Options

| Option | Pros | Cons |
|---|---|---|
| One audience, all content readable by every pilot user | Simple to explain and test | Excludes anything more restricted |
| Separate index per audience | Strong isolation | Some duplication and more to operate |
| Permissions per document | Most flexible | Custom identity code; mistakes silently hide content; the service trusts the identity it is given |

## Decision and rationale

Use one audience in the pilot.

- **Authentication:** reuse Entra ID rather than create a second directory. Every call carries a token that the Gateway verifies.
- **Authorization:** a valid sign-in isn't enough. A person or agent must be explicitly assigned to the Hub's audience.
- **Two kinds of callers:** an engineer's agent uses the engineer's identity. An autonomous agent has its own, never shared or borrowed, with a named owner.
- **Disclosure:** some readers have no access to the source repository. The source's owner therefore approves each page for this audience. Neither access grants the other.

If a second audience appears, add a separate index before considering per-document permissions.

## Consequences

- Restricted pages can't be published in the pilot, even if useful.
- An approved caller can eventually read everything published.
- Consumers read pages only through the Gateway. The orientation text (ADR-008) is the one exception. The service's own roles and named administrators are the only other readers of the index and bucket.
- One Gateway accepts either OAuth tokens or AWS signatures, not both. If a required agent can't get an Entra ID token, that needs a second Gateway and a new decision.
- The agent never supplies or chooses the identity.

## Follow-ups

- Security must confirm the audience, including for protection concepts.
- Test Entra ID with each Kiro client in scope. Their sign-in methods differ.
- Test an autonomous agent's own identity. A local pilot doesn't prove it, and Kiro's documentation says its cloud sessions can't use a client secret.
- Confirm what the logs show about each caller, and how soon removed access takes effect.

## History

- v0.5: separated authentication from authorization, added autonomous agents, and replaced the rule "publish only what every member may already read", which can't hold for consumers without GitHub access.
- v0.4: previous text in `archive/v0.4/adr`.
