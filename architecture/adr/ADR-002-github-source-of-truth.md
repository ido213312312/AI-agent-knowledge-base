# ADR-002: GitHub is the source of truth, the index is a rebuildable copy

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

Knowledge needs review, ownership, history and a way to undo mistakes. GitHub already provides these and engineers already work there. `vesper-docs` exists but is new and has no agreed standard. The existence of a file or branch in GitHub also doesn't mean its content is approved.

## Options

| Option | Pros | Cons |
|---|---|---|
| Author in GitHub, publish a copy | Reuses reviews and history; index can be rebuilt; retrieval engine can be replaced | Delay between merge and search; needs a publisher |
| Author directly in a knowledge service | Immediately searchable | Second source of truth; weaker review; lock-in |
| Index GitHub repositories as they are | Fast start | Drafts, history and outdated files become answers |

## Decision and rationale

Author and approve in GitHub. Publish only approved content from default branches of allowlisted repositories and paths. Drafts, unmerged work and history stay out of the index rather than being filtered at query time, because we could not confirm that an administrator can enforce such a filter.

## Consequences

- Nobody edits content in AWS.
- Losing the index is an outage, not data loss.
- Excluded history remains readable in GitHub, so an agent can follow a link when it needs old rationale.

## Follow-ups

- Agree which repositories and paths are eligible.
- Confirm that `vesper-docs` is the right home for shared knowledge.
