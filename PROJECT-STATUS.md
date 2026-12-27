# Vesper Knowledge Hub: project status

| | |
|---|---|
| **Baseline** | HLD Draft v0.5 |
| **Updated** | 2026-12-27 |
| **Author** | Anonymous |
| **Stage** | HLD, ready for discussion and validation. The execution plan is drafted and awaits review. No GitHub Issues exist yet. The LLD and implementation have not started |

## Where things are

| Item | Location |
|---|---|
| HLD | [architecture/HLD-vesper-knowledge-hub.md](architecture/HLD-vesper-knowledge-hub.md) |
| Decisions | [architecture/adr](architecture/adr) |
| Editable diagrams | [architecture/diagrams/vesper-knowledge-hub.drawio](architecture/diagrams/vesper-knowledge-hub.drawio) |
| Execution plan and Issue drafts | [architecture/Vesper-Knowledge-Hub-Project-Execution-Plan.md](architecture/Vesper-Knowledge-Hub-Project-Execution-Plan.md) |
| Validation plan | [architecture/Validation-Plan.md](architecture/Validation-Plan.md) |
| Review behind v0.5 | [architecture/Architecture-Review-Summary.md](architecture/Architecture-Review-Summary.md) |
| Previous version | [archive/v0.4](archive/v0.4) |
| Version history | [architecture/CHANGELOG.md](architecture/CHANGELOG.md) |
| Resume in a new AI session | [CONTINUATION-PROMPT.md](CONTINUATION-PROMPT.md) |
| Original project context | [context](context) |

The `context` files were written before the HLD. Where they differ, the HLD is newer.

## Decisions

All are **Proposed**. None is Accepted.

| ADR | Decision |
|---|---|
| 001 | Store knowledge, not live state. Link to what an agent can read reliably at its source |
| 002 | GitHub holds the approved pages. The index is a rebuildable copy. Existing documents aren't migrated |
| 003 | One page, one authority, state, scope and owner |
| 004 | Bedrock Managed Knowledge Base behind AgentCore Gateway, conditional on the reuse review and the service decision |
| 005 | Return passages and full pages, not generated answers |
| 006 | One audience. People and agents are explicitly assigned. Microsoft Entra ID is proposed |
| 007 | Scheduled publishing, about hourly. Urgent withdrawal blocks access first |
| 008 | MCP over HTTPS, with a client-neutral orientation text |
| 009 | Code knowledge as approved pages. Code is read live. No code index or extraction in the first version |

## Open questions

The full wording and what each one blocks are in HLD section 9.

| # | Topic | Stakeholder | Answer |
|---|---|---|---|
| Q1 | HLD approver, service decision maker, topic owners | Team lead | Open |
| Q2 | Classification and audience | Security architect | Open |
| Q3 | Reuse of the internal Bedrock service | Service owner | Open |
| Q4 | Service approval in Frankfurt | Security architect | Open |
| Q5 | Private connectivity | Thunder, security architect | Open |
| Q6 | Suitability of the hosting account | Thunder, security architect | Open |
| Q7 | Entra ID identity for people and autonomous agents | Entra ID administrators | Open |
| Q8 | Custom MCP server in each Kiro client | Kiro administrators, security architect | Open |
| Q9 | First agent outside a workstation, or a strategic investment | Team lead, security architect | Open |

## Known gaps

- The original Vesper HLD template was not available. The structure follows recorded template fields.
- Gates G0-G2 have no recorded definition.
- The organizational Issue templates and example projects were not available. The Issue drafts use a neutral format.
- The organizational repository for these documents is not confirmed. `vesper-docs` is the proposed home.

## Handling

These documents are for authorized internal use only. Do not publish them to a public repository unless an authorized organizational owner approves it.

## Next step

1. Review the Issue structure in the execution plan (KH-0 to KH-8). Create Issues only after it is approved. The plan recommends starting with KH-0, KH-1, KH-2 and KH-5.
2. Get Q1 from the team lead, and ask Q9 in the same conversation.
3. Answer Q3 (KH-1). It may change or remove Q4-Q8.
4. Discuss Q2 and Q4-Q6 with Thunder and the security architect, using the trust and network diagrams.
5. Run the content check as soon as Q1 and Q2 are answered.
