# Vesper Knowledge Hub: validation plan

| | |
|---|---|
| **Status** | Proposed. Nothing has been run |
| **Date** | 2026-12-27 |
| **Author** | Anonymous |
| **Supports** | [HLD Draft v0.5](HLD-vesper-knowledge-hub.md), sections 8 and 8.1 |

## 1. Purpose

Two questions need separate answers:

1. **Does approved knowledge improve agents' work?** Plain files can answer this, before any infrastructure.
2. **Do we need a service to deliver it?** Better answers can't prove this. It depends on who can't read files, and on control.

A good result for question 1 is not evidence for question 2.

## 2. What we compare

| Step | Configuration | What it tells us |
|---|---|---|
| **1. Content check** | **A.** Today's agent and tools | The starting point |
| | **B.** A, plus the orientation text and the approved pages as files | Is the knowledge useful? |
| **2. Only if B is better** | **S.** A, plus the orientation text without the pages | Was the short text enough? |
| **3. Service test** | **C.** B's orientation text and pages, read through a service by an agent with no local files | Is the service no worse than files, for a consumer that has none? |

- Step 3 uses the internal Bedrock service if it fits, or a small approved test. It doesn't need the full Hub.
- Native client indexing (such as Kiro's knowledge features) can be added as an extra run of B, if it is already approved. It can't serve agents outside the client, so it doesn't decide anything alone.
- Use the same pages, model version and tools in every run. Start from a clean workspace, with no memory or global guidance left over.

## 3. Knowledge collection

10–15 pages from the first content chain in HLD section 8, plus a module and a coding convention. Include difficult cases, because ten clean pages make any method look good:

- A security requirement with an exception
- An accepted decision, and an older document that contradicts it
- A project or capability description
- A Terraform module whose approved release isn't the latest one
- Two similar pages that are easy to confuse
- A coding convention
- A dependency between two repositories
- One large HLD, tested both whole and as short pages

## 4. Questions and tasks

- **About 20 short questions,** taken from real past mistakes. At least five are kept from the people who write the pages. Some have no answer in the collection, and some don't need the Hub at all.
- **Two longer design tasks,** run three times per configuration. One repeats the IaC testing framework design. Someone other than the author chooses the second.

Someone other than the page author scores the results, without knowing which configuration produced them.

## 5. What we measure

| Measure | How |
|---|---|
| Wrong assumptions in the first draft | Count against a list agreed in advance. **The main measure** |
| Right page and right authority used | Correct source, version and binding level |
| Hub used when needed | Consulted when needed, and not when not needed |
| Missing knowledge admitted | Says "not covered" instead of guessing |
| Reviewer minutes per page | Recorded while preparing the pages |

Report counts, not percentages. The sample is too small for statistical claims.

**When an answer is wrong,** give the agent the correct page and ask again:

| Result | Cause | Fix |
|---|---|---|
| Correct now, and the agent never searched | The agent didn't ask | Orientation text |
| Correct now, and it did search | The page wasn't found | Page wording, structure or search |
| Still wrong, page is right | The page was misread | Clearer page, or the model |
| Still wrong, page is wrong or missing | Knowledge | Fix or write the page |

## 6. Security tests

Each test passes or fails. None is an average.

**At the service test:**

- Labels arrive with every passage and every full page.
- A full page can be read through the service's own endpoint.
- A withdrawn page can't be found by search or read in full.

**Before the pilot, on the Hub itself:**

- A signed-in caller who isn't assigned to the audience is refused.
- A caller can't reach the index or bucket without the Gateway.
- An access block at the Gateway takes effect, and removal finishes within the agreed time.
- A page containing an injected instruction doesn't cause an unauthorized action.

## 7. Decisions

| Evidence | Decision |
|---|---|
| Pages don't reduce wrong assumptions, or reviewers dispute them | Fix the content first |
| Pages help, and every consumer can read the repository | Stay with files |
| Pages help, a consumer can't use files, and the internal service passes the reuse test | Reuse it |
| Pages help, a consumer or security need can't be met by files, and reuse fails | Build the Hub |
| No consumer is named, but the team lead wants the capability | Build as a strategic investment, recorded as such |
| Topic map and page reading find everything the search does | Defer search |
| Security rejects the audience or collection, or nobody maintains pages | Reconsider the architecture |

## 8. Before starting

- Q1: a topic owner for each page
- Q2: classification, including copies on workstations
- An agreed list of wrong assumptions to count
- Approval for any test that uses an AWS service
