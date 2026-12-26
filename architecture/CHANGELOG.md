# Vesper Knowledge Hub: changelog

**Author:** Anonymous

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
