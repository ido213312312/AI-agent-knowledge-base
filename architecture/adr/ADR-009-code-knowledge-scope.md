# ADR-009: Include code knowledge, defer the indexing method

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

Agents need to understand how our code is organized as well as our concepts. They misjudge how modules, Terragrunt units and workflows depend on each other across repositories, and a wrong assumption could lead to a destructive change. GitHub search finds references but doesn't show that the list is complete. The repositories and existing documentation haven't been mapped yet.

## Options

| Option | Pros | Cons |
|---|---|---|
| Code pages plus lists of known dependencies | Readable; small; answers the questions agents get wrong today | Covers only what we choose to describe or extract |
| Index all source code now | Broad coverage | Duplicates GitHub; chosen before we know what is needed |
| Dedicated code analysis platform | Deep code navigation | Another system to run, without proven need |
| GitHub tools only | Nothing to build | Leaves cross-repository questions open |

## Decision and rationale

Include code knowledge in the Hub's normal scope. Pages explain repository structure, modules, functions, workflows and conventions, and link to real examples. Dependencies between components are extracted from source where possible. Each list states its commit, the repositories covered and what it couldn't resolve. It is titled *known dependencies*, never *impact analysis*. The extraction and indexing method is chosen after the mapping activity, not in this HLD.

## Consequences

- The code itself stays in GitHub, and agents read it there.
- `terragrunt plan` and review remain the proof before any change.
- Extracted lists are labeled as extracted, not human-approved.
- This may overlap with the test-impact analysis considered for the testing framework. Build it once.

## Follow-ups

- Map repositories, existing documentation and missing knowledge.
- Choose the method in the LLD, starting with what existing tools such as Terragrunt can already report.
- Reconsider deeper code indexing only if evaluation shows missed code questions.
