# ADR-009: Include code knowledge, without a code index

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

Agents need to understand how our code is organized as well as our concepts. They misjudge how modules, Terragrunt units and workflows depend on each other across repositories, and a wrong assumption could lead to a destructive change. GitHub search finds references but doesn't show that the list is complete. The repositories and existing documentation haven't been mapped yet.

## Options

| Option | Pros | Cons |
|---|---|---|
| Human-approved code pages, with the code read live | Readable; small; no new component | Covers only what we choose to describe; exact details need repository access |
| Generated module interfaces or dependency lists | Exact for a named release; useful without repository access | An extraction component to secure and run; free text and defaults may expose details |
| Index all source code now | Broad coverage | Duplicates GitHub; chosen before we know what is needed |
| Dedicated code analysis platform | Deep code navigation | Another system to run, without proven need |
| GitHub tools only | Nothing to build | Leaves cross-repository questions open |

## Decision and rationale

Include code knowledge in the Hub's normal scope, as human-approved pages. The code itself is read live.

- **In the Hub:** purpose, limits, conventions, important dependencies, and the release a page describes.
- **At the source:** code, inputs and outputs, examples, version pins and deployments. An agent reads them at the pinned release.

Main, the latest release, the release approved for new work and the deployed release can differ. The one approved for new work is stated in one place by the module's owner, and pages refer to it.

**Generated facts are not in the first version.** They are added only if a consumer that can't read the repository needs them, or if evaluation shows that agents miss dependencies. They would then be labeled *extracted*, tied to a named release, and allowed only after the source's owner approves the source and the type of fact. A dependency list would be titled *known dependencies*, never *impact analysis*.

## Consequences

- Everything published in the first version is human-approved.
- An agent without repository access can plan and explain, but says which code details it couldn't check. An agent that writes and validates Terraform needs the repository anyway.
- If code and a page disagree, the code shows what happens and a requirement shows what must be true. The agent reports both.
- `terragrunt plan` and review remain the proof before any change.
- A later dependency list may overlap with the test-impact analysis considered for the testing framework. Build it once.

## Follow-ups

- Map repositories, existing documentation and missing knowledge.
- Confirm where the release approved for new work is stated today.
- Test whether agents answer cross-repository questions with GitHub search and what Terragrunt reports.
- Reconsider generated facts or code indexing only if that test shows missed questions.

## History

- v0.5: the dependency extraction component was removed from the first version, because no requirement for it has been shown. Version rules were added.
- v0.4: previous text in `archive/v0.4/adr`.
