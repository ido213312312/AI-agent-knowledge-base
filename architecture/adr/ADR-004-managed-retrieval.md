# ADR-004: Managed retrieval on AWS

| | |
|---|---|
| **Status** | Proposed (conditional on the reuse review and the service decision) |
| **Date** | 2026-12-26, revised 2026-12-27 for HLD v0.5 |
| **Author** | Anonymous |
| **Project issue** | Not created yet |
| **Deciders** | To be named |
| **Track** | B, Internal Tool (proposed, to confirm) |
| **HLD** | [Vesper Knowledge Hub](../HLD-vesper-knowledge-hub.md) |

## Context

Consumers include agents outside an engineer's workstation, possibly without GitHub access. The Hub needs parsing, indexing, search and an agent endpoint for them. Vesper has little experience operating vector databases or search systems, and running them isn't our product. AWS is our primary cloud. An internal API built on Bedrock Knowledge Bases also exists, and its capabilities haven't been reviewed. The Hub is planned for the Platform Deployment Account in Frankfurt, an existing Spoke in our AWS network.

## Options

| Option | Pros | Cons |
|---|---|---|
| Maintained pages read as files, with no service | Nothing to operate; whole pages | Doesn't reach agents without repository access; no central withdrawal |
| Reuse the internal Bedrock service | Least to build; shared operation | Unknown approval, isolation, deletion, citations and support |
| Bedrock Managed Knowledge Base with AgentCore Gateway | AWS runs ingestion, storage, search and the MCP endpoint; pay per use; both available in Frankfurt | Little control over ranking; GitHub isn't a listed connector, so S3 is needed |
| Direct access to a managed knowledge base, without a Gateway | One less service | Every consumer needs AWS credentials and its own integration |
| Bedrock customer-managed knowledge base | More control | We run the vector store and pipeline; no native Gateway integration or document permissions |
| Custom thin search service | Simple and predictable for a small corpus | We build and support it |
| Self-managed search platform | Full control | Highest operational load |

## Decision and rationale

The **target** is Bedrock Managed Knowledge Base behind AgentCore Gateway, with standard retrieval. It is justified by reach and control, not by better answers than files.

Building it depends on the service decision in HLD section 8: every consumer can read files, so no service is needed; the internal service passes the reuse test; or a named consumer or security need justifies building. Vesper may also build it as a strategic investment, recorded as such.

Agentic retrieval is excluded at first because it costs more and overlaps with reasoning the agent already does.

## Consequences

- The publisher, content checks, identity integration and evaluation remain Vesper's work.
- The pages are identical in every option, so content work is never wasted.
- If the topic map and page reading find everything the search does, search can be deferred.
- Content stays in GitHub, which limits lock-in to the retrieval engine.
- These services run outside our VPC. Private access to the Gateway is a requirement, and the network path is an open question in HLD section 9.

## Follow-ups

- Complete the reuse review.
- Name the first consumer outside a workstation (Q9).
- Confirm approval of both services for this data, where managed models process it, and encryption key options.
- Run the content check with plain files before the service decision.

## History

- v0.5: AWS stays the target. The justification, two alternatives and the service decision were added.
- v0.4: previous text in `archive/v0.4/adr`.
