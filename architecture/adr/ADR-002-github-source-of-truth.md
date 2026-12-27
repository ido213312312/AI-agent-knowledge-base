# ADR-002: GitHub holds the approved pages, the index is a rebuildable copy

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

Knowledge needs review, ownership, history and a way to undo mistakes. GitHub already provides these and engineers already work there. `vesper-docs` exists but is new and has no agreed standard. The existence of a file or branch in GitHub also doesn't mean its content is approved. Some information is owned by other teams or lives outside GitHub.

## Options

| Option | Pros | Cons |
|---|---|---|
| Author in GitHub, publish a copy | Reuses reviews and history; index can be rebuilt; retrieval engine can be replaced | Delay between merge and search; needs a publisher |
| Author directly in a knowledge service | Immediately searchable | Second source of truth; weaker review; lock-in |
| Index GitHub repositories as they are | Fast start | Drafts, history and outdated files become answers |

## Decision and rationale

Author and approve in GitHub. Publish only approved pages from default branches of allowlisted repositories and paths. Cross-cutting knowledge lives in `vesper-docs`; documentation of a single repository may stay beside its code.

GitHub is authoritative for *what the Hub publishes*, not for information owned elsewhere. A page about such information names its owner and the version checked, and the owner's source wins any conflict.

Drafts, unmerged work and history stay out of the index rather than being filtered at query time. A filter is possible, but content that was never published can't leak through a filter mistake.

## Consequences

- Nobody edits content in AWS.
- Existing documents are not migrated. A document is published whole only if one header and one audience are true for every section. Otherwise its lasting content moves to short pages and the original stays where it is.
- Losing the index is an outage, not data loss. Leaking it is an incident (ADR-007).
- An agent with GitHub access can still find old documents, so a replaced document carries a "superseded by" note.

## Follow-ups

- Agree which repositories and paths are eligible.
- Confirm that `vesper-docs` is the right home for shared knowledge.

## History

- v0.5: added information owned outside GitHub, the rule for existing documents, and a better reason for excluding drafts. AWS documents an administrator-set filter, so the earlier reason no longer held.
- v0.4: previous text in `archive/v0.4/adr`.
