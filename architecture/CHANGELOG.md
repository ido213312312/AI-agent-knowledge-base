# Vesper Knowledge Hub: changelog

**Author:** Anonymous

## v0.5 (2026-12-27)

Follows a review by seven separate AI reviewers. The target architecture on AWS is unchanged. The reasoning, scope and knowledge model are clearer, and one component was removed.

**Simplified**

- **Dependency extraction** is no longer a component. Everything published in the first version is approved by a person (HLD 3.2, ADR-009). This also removes the conflict between "approved content only" and extracted lists.
- The page type table moved to ADR-003. The decision summaries, cost section and alternatives are shorter.

**Clarified**

- **Consumers:** the Hub isn't tied to Kiro, a workstation or GitHub access. Cloud and autonomous agents are intended consumers (HLD 1.3).
- **Why a service:** reach and control, not better answers. Building it is a separate **service decision** before the LLD (HLD 5, 8, ADR-004).
- **How information enters:** one test decides whether a document is published whole. A 70-page HLD is neither migrated nor rewritten (HLD 3.4, ADR-002).
- **Unit of knowledge,** and what the Hub holds compared with what it links to (HLD 3.3, ADR-001, ADR-003).
- **Versions of code:** main, latest, approved for new work and deployed can all differ (HLD 3.3, ADR-009).

**Added**

- **Full pages through the Hub,** so agents without GitHub access can see exceptions (HLD 3.5, 4.1, ADR-005).
- **Orientation text** instead of a Kiro steering file (HLD 3.5, ADR-008).
- **Explicit assignment** to the audience, and separate identities for autonomous agents (HLD 4.2, ADR-006).
- **Urgent withdrawal,** separate from a failed publish (HLD 6.3, ADR-007).
- **Q9:** the first agent outside a workstation. Q1, Q2, Q4 and Q6–Q8 were widened.
- [Validation plan](Validation-Plan.md) and [review summary](Architecture-Review-Summary.md).

**Corrected**

- A rebuild doesn't fix a leak (HLD 3.1).
- ADR-005 no longer promises that search returns nothing when knowledge is missing, or both sides of a conflict.
- "Only the Gateway can query" now names the service roles and administrators that also can (HLD 4.2).
- Prices now cite AWS directly. Claims from two security papers were narrowed (HLD 6.1, 6.2).
- A second maintainer is required before production, not before the pilot (HLD 7).

**Diagrams:** all five updated. The network diagram adds a cloud environment and still shows no network route.

## v0.4 (2026-12-26)

Refines v0.3, with v0.1 as the reference for structure, style and depth.

- **Network:** the diagram now shows logical communication only. The route through the network Hub and a specific VPC endpoint was removed, because it isn't confirmed. Private connectivity stays a requirement (HLD 4.1, Q5).
- **Entry point:** AgentCore Gateway, reached by MCP over HTTPS (HLD 4.1, ADR-008).
- **Code knowledge:** stays in scope, but the extraction and indexing method is deferred until repositories are mapped (HLD 3.3, 3.6). ADR-009 is revised and renamed.
- **Open questions:** reduced from ten to eight, each with a stakeholder (HLD 9).
- **Other ADRs:** 001, 004 and 008 have small wording updates. 002, 003, 005, 006 and 007 are unchanged from v0.3.

## v0.3 (2026-12-26)

Returned to the v0.1 structure and nine ADRs. Added the deployment context, Entra ID, code knowledge, official AWS icons and a network diagram.

## v0.2 (2026-12-26)

Added detailed network, authentication and hosting sections. Superseded by v0.3.

## v0.1 (2026-12-26)

First HLD, nine ADRs and four diagrams.
