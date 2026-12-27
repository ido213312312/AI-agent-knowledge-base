# Vesper Knowledge Hub | Context pack

Copy CLAUDE.md, KICKOFF.md and the context/ directory into the root of the Knowledge Hub repository, after reviewing organization-approved information handling and the destination AI service. If the repository already has CLAUDE.md, merge the relevant context and document references instead of overwriting it. Keep the context private and use a controlled review/commit process.

Open Claude Code from the repository root. Enter Plan Mode (e.g. /plan in a supported Claude Code interface) and send the request in KICKOFF.md. Explicitly ask Claude to read the context folder; this pack keeps detailed context separate from the small persistent project instructions.

## Contents

- CLAUDE.md: short persistent orientation and guardrails; no preselected technology.
- context/01-organization-and-team.md: team roles, organization, consumers and ownership.
- context/02-existing-platform.md: AWS Toolchain, GitHub, repos and IaC.
- context/03-security-and-guardrails.md: existing boundaries and discovery.
- context/04-engineering-practice-and-initiatives.md: work tracks, design process, testing, Factory, AI enablement and friction.
- context/05-knowledge-hub-problem-and-discovery.md: mission, candidate corpus, requirements and open design questions.
- KICKOFF.md: first discovery/planning prompt.

## Provenance and limitations

- User-provided conversation context, consolidated in Vesper_DevEx_Master_Knowledge_Base.md (2026-12-16), plus discussions through 2026-12-26.
- Knowledge Hub conceptual discussions and Vesper_Knowledge_Engineering_Guide.md (2026-12-23). This context pack intentionally does not inherit that guide's suggested implementation architecture.
- Recent Platform Factory and Kiro Crew discussions as described by the initiator.
- Claude Code documentation: https://code.claude.com/docs/en/how-claude-code-works ; https://code.claude.com/docs/en/large-codebases ; https://code.claude.com/docs/en/commands .

Source facts are user-reported and historical; no live inspection or organizational architecture/security approval is implied. Avoid sharing internal details outside the authorized environment.

Snapshot: 2026-12-26.
