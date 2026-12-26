# ADR-006: Single audience with verified caller identity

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

Repository permissions don't follow content into an index. Without a deliberate access model, the Hub would become a way around them. Today Kiro and Crew Bots run locally as the engineer, but future agents may run in the cloud with their own identity. Microsoft Entra ID is the existing identity provider and already signs users in to Kiro.

## Options

| Option | Pros | Cons |
|---|---|---|
| One audience, all content readable by every pilot user | Simple to explain and test | Excludes anything more restricted |
| Separate index per audience | Strong isolation | Some duplication and more to operate |
| Permissions per document | Most flexible | Custom identity code; mistakes silently hide content; the service trusts the identity it is given |

## Decision and rationale

Use one audience in the pilot and publish only content that all its members may already read. Reuse Entra ID rather than create a second user directory. Every call carries a token that the Gateway verifies, so audit works now and other models remain possible. If a second audience appears, add a separate index before considering per-document permissions.

## Consequences

- Restricted pages can't be published in the pilot, even if useful.
- The Gateway is the only allowed read path to the index.
- The agent never supplies or chooses the identity.

## Follow-ups

- Security must confirm the audience, including for protection concepts.
- Test the Entra ID sign-in with Kiro and Crew Bots. Kiro needs a client registered in Entra ID in advance.
- A local pilot doesn't prove the identity design for cloud-hosted agents.
