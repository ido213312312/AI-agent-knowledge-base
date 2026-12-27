# 05 | Knowledge Hub: problem, objectives and discovery

## Current stage

This file records the problem and the discovery questions as they stood before the design. The project has since moved to the HLD stage, and the baseline is HLD Draft v0.5 in `architecture/`. All of its decisions are proposed, not accepted. Where this file and the HLD differ, the HLD is newer. See `PROJECT-STATUS.md` for decisions, open questions and next steps.

## Project identity

Vesper Knowledge Hub is a new AI engineering initiative. A GitHub repository has been opened and connected to the user's Claude project/Claude Code workflow. Its contents and configuration have not been inspected. The purpose is to establish team knowledge infrastructure, not implement a preselected RAG product.

Mission: design, build, and maintain an automated, secure, production-grade enterprise knowledge platform that bridges organizational sources of truth and approved AI-enabled engineering workflows.

Primary initial consumers: Vesper engineers, Kiro IDE/CLI, Kiro Crew agents/bots and other authorized engineering agents. The wider engineering organization is a potential future audience, subject to proven value, permission and ownership.

## Current problem

There is no known shared, continuously maintained, Vesper-specific knowledge layer equally available to the team's engineers and agents. The initiator currently saves working knowledge in a personal workspace containing documents/notes, workstreams, decisions and technical context. This helps individual continuity but is not a sufficiently reliable team-wide source. Agents may need repeated context prompts or manual file investigation. Knowledge sources are distributed across Git repositories, documentation, architecture artifacts and human expertise. The exact inventory and existing synchronization practices remain to be discovered.

The Hub should bridge existing sources rather than create a competing copy of all team knowledge. It must be possible to understand what was actually approved, what is only an idea, what has been implemented, what is current, and where evidence comes from.

## Desired outcomes (not a design)

- A team-level, queryable knowledge capability accessible to approved agents and humans.
- Automatically maintained knowledge from approved source systems; changes, removals, versions and update lag are handled deliberately.
- Consistent answers that allow users to trace technical claims to authoritative source material.
- Useful coverage of Vesper's code/repository structures, architectural decisions, platform operations, team processes and documentation.
- Improved context sharing across agents without manual copying or relying on one person's chat history.
- Secure operation respecting existing identities, classifications and trust boundaries.
- Production-grade reliability, operational ownership, observability, error handling, rebuild/recovery, evidence of quality, and maintainability. Specific SLOs and acceptance thresholds have not been agreed.
- A design that can evolve with changing knowledge types, models, sources and consumers.

## Candidate knowledge sources

Do not equate candidates with permission to ingest them.

| Knowledge category | Examples | Questions |
|---|---|---|
| Team foundation | Charter, responsibilities, terminology, product boundaries | Who owns and approves the source? |
| Architecture | HLD, LLD, dependency diagrams, workflows, contracts | Is the document current, historical or target? |
| Decisions | ADRs, rationale, consequences, alternatives | How are superseded decisions represented? |
| Repository and code knowledge | Approved team repos, module definitions, buildspecs, workflows, configuration schemas, code relationships | What must be searchable; what must be retrieved live; what is too sensitive? |
| Operational knowledge | Approved runbooks, known issues, troubleshooting and postmortems | What can be shared, and when must a live status API be used? |
| Customer enablement | Onboarding, usage guides, Golden Paths, FAQs | What is the public-to-customer versus internal boundary? |
| Workstreams | Approved roadmap, issues, project status, meeting decisions | How to avoid stale status and duplicate personal notes? |

The source systems should remain authoritative where appropriate. There may be different needs for exact code, semantic document retrieval, structural dependency analysis and current system status. Do not assume that one type of indexing should handle them all.

## Existing organizational capability and platform preferences

The user reports that a colleague developed a solution exposing an API backed by AWS Bedrock Knowledge Bases to index knowledge. This is an important discovery opportunity. It might already solve part of the problem, but its API contract, read/write/update/delete support, supported inputs, security semantics, indexing strategy, tenancy, availability, operating team and cost model are not known. The architecture must not assume it is suitable before reviewing it.

AWS and GitHub Enterprise are established primary platforms. Approved AWS-native capabilities are natural candidates; approved open-source solutions are equally permissible for consideration. Potential approaches include conventional search, RAG, managed knowledge services, custom retrieval, structural code intelligence and direct source API access. Previous conversations about Bedrock, vector databases, CodeGraph/SpannerCG and MCP were exploratory. At discovery, none was selected for this project. The HLD now proposes specific services, conditional on reviewing the existing internal service. Do not design for a specific solution solely because it appears in historical material.

## Representative problems to test

Examples, not pre-agreed test requirements:
- Why does Vesper separate Catalog, Workshop and Runtime, and what is the approved rationale?
- Where is a particular Terraform module or GitHub workflow defined, and what release is referenced?
- What is the current knowledge about a platform migration, including the customer-facing instructions?
- What does a particular ADR say and has it been superseded?
- Which code/configuration references need to be investigated if a module changes?
- What is known about the scope of Vesper versus Thunder and Storm?
- What do engineers need for onboarding and troubleshooting?
- Can an agent explain the testing design while distinguishing proposed design, deployed facts and unknowns?
- Can an unauthorized consumer be prevented from retrieving restricted content, including indirect disclosures?
- Can the system prove the source/version and identify the absence of evidence rather than hallucinate?

## Key discovery questions (technology-neutral)

1. What are the highest-value engineer/agent workflows? What pain or time can we measure today?
2. Which sources already exist, which owners manage them and how accurate/fresh are they?
3. Which knowledge types require actual documents, semantic search, exact code/source access, metadata, structural relationships or live information?
4. Which sources/revisions/classes may be published, and which consumers can access them?
5. What are the actual interfaces and limitations of the existing enterprise Knowledge service?
6. What is the approved runtime/deployment/network model for the future Hub and the consumers?
7. How should source changes, deletion, provenance, conflicting facts, drafts, historical revisions and ownership be handled?
8. How much content, frequency of change, concurrency, latency, quality and cost should we expect?
9. What is the smallest safe proof of value? What comparison baseline and evaluation questions will tell us if it works?
10. What is the lifecycle for decisions, documentation and operational maintenance? What is Vesper responsible for versus another provider?
11. How can the system be expanded or replaced without binding all consumers to one implementation?
12. What are the required organizational reviews and acceptance criteria before production?

## Evidence labels

- REPORTED CURRENT: described by the initiator or prior context as existing; independently unverified.
- PRIOR DESIGN: decisions for earlier Vesper projects, not Knowledge Hub decisions.
- ASPIRATION: desired capability or future direction.
- OPEN: evidence/decision needed.
- ILLUSTRATIVE: hypothetical example, not actual repository code or policy.

Use these distinctions during planning. Existing project files or approved internal records can supersede this context; update the document with the basis for any change.
