# ADR-004: Managed retrieval on AWS

| | |
|---|---|
| **Status** | Proposed (conditional on the reuse review) |
| **Date** | 2026-12-26 |
| **Author** | Anonymous |
| **Project issue** | Not created yet |
| **Deciders** | To be named |
| **Track** | B, Internal Tool (proposed, to confirm) |
| **HLD** | [Vesper Knowledge Hub](../HLD-vesper-knowledge-hub.md) |

## Context

The Hub needs parsing, indexing, search and an agent endpoint. Vesper has little experience operating vector databases or search systems, and running them isn't our product. AWS is our primary cloud. An internal API built on Bedrock Knowledge Bases also exists, and its capabilities haven't been reviewed. The Hub is planned for the Platform Deployment Account in Frankfurt, an existing Spoke in our AWS network.

## Options

| Option | Pros | Cons |
|---|---|---|
| Reuse the internal Bedrock service | Least to build; shared operation | Unknown approval, isolation, deletion, citations and support |
| Bedrock Managed Knowledge Base with AgentCore Gateway | AWS runs ingestion, storage, search and the MCP endpoint; pay per use; both available in Frankfurt | Little control over ranking; GitHub isn't a listed connector, so S3 is needed |
| Bedrock customer-managed knowledge base | More control | We run the vector store and pipeline; no native Gateway integration or document permissions |
| Custom thin search service | Simple and predictable for a small corpus | We build and support it |
| Self-managed search platform | Full control | Highest operational load |

## Decision and rationale

Prefer managed services. **First review the internal service** against the reuse test in HLD section 9. If it doesn't fit, use Bedrock Managed Knowledge Base behind AgentCore Gateway, with standard retrieval. Agentic retrieval is excluded at first because it costs more and overlaps with reasoning the agent already does.

## Consequences

- The publisher, content checks, identity integration and evaluation remain Vesper's work.
- Content stays in GitHub, which limits lock-in to the retrieval engine.
- These services run outside our VPC. Private access to the Gateway is a requirement, and the network path is an open question in HLD section 9.

## Follow-ups

- Complete the reuse review.
- Confirm approval of both services for this data, data handling terms and encryption key options.
- Compare results with plain files before the pilot.
