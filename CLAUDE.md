# Vesper Knowledge Hub | Project context

The project is at the HLD stage. The current baseline is HLD Draft v0.5 in `architecture/`. Its decisions are proposed, not accepted. The previous version is in `archive/v0.4/`. **Read `PROJECT-STATUS.md` first**: it lists the decisions, open questions and next step. The LLD and implementation have not started.

## Mission

Design, build, and maintain an automated, secure, production-grade enterprise knowledge platform that bridges Vesper's organizational sources of truth (Git repositories, source code, ADRs, architecture and technical documentation) with authorized engineers and AI agents, including Kiro and Kiro Crew agents.

## Read before planning

The following documents are project context, not implementation specifications:

- `context/01-organization-and-team.md`: organizational boundaries, Vesper's charter, customers and responsibilities.
- `context/02-existing-platform.md`: current Toolchain, AWS account model, source control, infrastructure-as-code, and GitHub operating model.
- `context/03-security-and-guardrails.md`: security constraints and questions requiring confirmation.
- `context/04-engineering-practice-and-initiatives.md`: work model, engineering governance, current initiatives and known friction.
- `context/05-knowledge-hub-problem-and-discovery.md`: knowledge problem, intended outcomes, candidate sources, open questions and technology-neutral scope.

`KICKOFF.md` was the first planning request and is kept for history. To resume, use `CONTINUATION-PROMPT.md`. Read the relevant context files in full before making architectural recommendations.

## Working principles

- Treat supplied context as a snapshot of user-described internal reality, not an audited environment inventory. Distinguish current/reported facts, prior design choices, aspirations, and open questions.
- Prefer the actual repository, current approved internal documentation, and direct user clarification over historical context when they conflict.
- Do not treat previously discussed Bedrock, RAG, code graphs, particular ingestion methods, MCP adapters, or any other technology as a preselected solution.
- Separate source-of-truth ownership, access control, retrieval, and operational requirements from implementation choices.
- Ask focused questions before committing to assumptions. Identify what can be learned from approved artifacts and what needs stakeholders.
- In discovery, propose alternatives and trade-offs before selecting architecture. Do not implement, provision cloud resources, modify permissions, install external dependencies, or publish anything without explicit user approval.
- Respect organization-approved tools, destinations, network access and information-handling policy. Do not request or surface credentials, actual sensitive policy bodies, or protected source contents unnecessarily.
- Keep context documentation current as verified facts change. Record decisions with rationale; do not silently rewrite assumptions as facts.

Snapshot: 2026-12-26. Intended for authorized internal use only.
