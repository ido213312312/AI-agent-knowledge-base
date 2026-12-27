# Vesper Knowledge Hub: architecture review summary

| | |
|---|---|
| **Date** | 2026-12-27 |
| **Author** | Anonymous |
| **Covers** | The review that led from HLD v0.4 to [v0.5](HLD-vesper-knowledge-hub.md) |

## 1. Conclusion

The architecture is sound, and AWS stays the target. v0.4 had three real gaps: it justified the service by answer quality instead of reach and control, it had no safe way to serve an agent without GitHub access, and it didn't explain how existing documents become usable knowledge. v0.5 closes them on paper. Two technical points still need a test: labels returned with every passage, and full pages read through the Gateway.

## 2. How the review was done

Seven AI reviewers with different roles read v0.4 and the product clarification, and wrote their own findings before reading earlier reviews. Three of them then answered challenges from the others.

**Limits.** All reviewers run on the same family of AI models, so agreement between them isn't proof. The author of v0.4 also wrote v0.5. Web pages were read through a text extraction tool, partly from stored copies. Nothing was tested in AWS, Kiro or GitHub, and no internal system was inspected. Web searches used generic terms only.

## 3. What the reviewers concluded

| Reviewer | Main conclusion |
|---|---|
| Principal software architect | Approve the direction and separate the decision to build. Of eight claimed benefits, only cloud reach and central control justify a service |
| Knowledge management | Publish whole or write a short page. A separate "sections" method isn't needed |
| Retrieval and context | A consumer without GitHub needs full pages from the Hub. Orientation can't depend on Kiro |
| Code and platform | Read code live at a named release. Later agreed that generated interfaces aren't needed yet |
| Cloud and security | A valid sign-in isn't authorization. Withdrawal must start by blocking access |
| Skeptical principal engineer | The scarce resource is reviewed knowledge, and the service creates none |
| Developer experience | Kiro clients differ in sign-in and guidance. Contributors should confirm, not classify |

**Agreed independently by several reviewers:** keep the AWS target, and review the internal service first; full pages through the Hub; ADR-005 promised too much; a missing owner blocks a topic, not the project.

## 4. Disagreements and decisions

| Question | Positions | Decision |
|---|---|---|
| Must a consumer be named before building? | Architect, skeptic: yes. Product view: cloud agents are already a requirement | The clarification settles the **direction**. The service decision needs a named consumer, a security need, or an openly recorded strategic choice |
| Is a read-only GitHub App better for the first cloud agent? | Skeptic: yes. Security: only if the repository's full history suits that agent | Listed as an alternative for one or two agents. Not the target, because credentials multiply with each agent |
| Publish generated module interfaces? | Code: yes. Security: names and types only. Skeptic: smallest version | Not in the first version. The code reviewer withdrew the proposal: an agent that validates Terraform needs the repository anyway |
| Does full-page reading add a component? | Retrieval: probably a small one. Security: acceptable behind the Gateway | The capability is required. The mechanism belongs in the LLD |
| Should an overdue rule disappear? | Knowledge: label it. Security: agreed | Stays available, labeled overdue |
| Is one maintainer enough for a pilot? | Knowledge, product: yes, limited. Risk: one engineer's notes | Limited pilot yes, production no |

## 5. Earlier recommendations

**Accepted**

- Lifecycle explained in the HLD, without turning six layers into architecture
- One approval process for every kind of source
- A small always-loaded context that isn't tied to one client
- Commit identifies the text, not its validity
- Critical rules written in advance, real failures deciding the rest
- A missing second reviewer limits scope instead of stopping the project
- Evaluation separated into finding, asking and understanding

**Accepted with changes**

- *Two publication categories, approved and extracted.* The first version has only approved pages. "Extracted" is defined in ADR-009 for later use
- *Hybrid document strategy.* Two outcomes: publish whole, or write a short page
- *Five test configurations.* Reduced to three steps
- *Value of centralization.* Accepted for reach, authorization and withdrawal. Shared context and less dependency on individuals come from the pages, not from the service

**Rejected**

- Four concerns or six layers as components
- Selective section indexing as its own mechanism
- A separate knowledge agent, knowledge graph or code index
- Storing Terraform source in the Hub

**Reversed from the previous review by this author**

- "Read the full page in GitHub at the returned commit." It fails for agents without GitHub access
- "Stop the project without a second reviewer." Too absolute
- Cloud agents treated as a distant future need

## 6. Scenarios

| | Scenario | v0.5 | What still needs proof |
|---|---|---|---|
| A | 70-page HLD | Supported. The original stays, and lasting content moves to short pages when needed | Whole versus short pages, in the content check |
| B | Knowledge held by an engineer | Supported. Interview, draft, confirmation by the person with authority | Expert time |
| C | Terraform change from Kiro IDE | Supported. Hub for convention and module, GitHub for code at the release | Where the approved release is stated today |
| D | Kiro CLI agent in the cloud, no clone | Supported in design | Identity, private route, full pages. Kiro's documentation says cloud sessions can't use a client secret |
| E | Several repositories and versions | Partly. The agent reads each pin live | Cross-repository questions |
| F | Autonomous agent designs CI/CD | Supported in design. A person approves the result | Agent identity; orientation loaded in its configuration |
| G | Superseded decision still exists | Supported. Old page withdrawn, old document marked | – |
| H | Module changed, page not updated | Partly. A source change opens a review | A behavior change behind the same interface can go unnoticed |
| I | Passage omits an exception | Supported. Full page before acting on a rule | Full-page mechanism |
| J | Sensitive page published | Supported. Block, remove, confirm, restore | Removal time; what logs show about callers |
| K | No reliable knowledge | Supported. The agent says so and reports the gap | Agent behavior, in the content check |
| L | New engineer | Mostly. Access, one endpoint, orientation text | Setup differs between Kiro clients |
| M | Many more sources | Review time and the single audience are the limits, not the index's documented quotas | Reviewer minutes per page |

## 7. Research that influenced the design

Strength: **official** documentation, **study**, **practitioner** account.

| Finding | Effect on v0.5 | Level | Source and strength |
|---|---|---|---|
| The Gateway's managed connector offers `Retrieve` and `AgenticRetrieveStream` only, with an administrator-set filter and a relevance score | Full-page gap recorded; ADR-002 and ADR-005 corrected | HLD, ADR | [AWS](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/gateway-target-connector-managed-kb.html), official |
| `GetDocumentContent` returns a download link valid for five minutes. The page doesn't say which knowledge base types it supports | The page must come through the Gateway | HLD, LLD | [AWS](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent-runtime_GetDocumentContent.html), official |
| The Gateway can send MCP instructions of up to 2,048 characters | Client-neutral orientation | ADR-008 | [AWS](https://docs.aws.amazon.com/bedrock-agentcore-control/latest/APIReference/API_MCPGatewayConfiguration.html), official |
| In MCP, server instructions are optional and a client may ignore them | A second delivery path is needed | ADR-008 | [MCP specification](https://modelcontextprotocol.io/specification/2025-11-25/schema), official |
| A Gateway uses OAuth or AWS signatures, not both | One identity type for all callers | ADR-006 | [AWS](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/resource-based-policies.html), official |
| By default, any user in an Entra tenant can sign in to a registered app. Assignment can be required, for services too | Caller authorization control | HLD, ADR-006 | [Microsoft](https://learn.microsoft.com/en-us/entra/identity-platform/howto-restrict-your-app-to-a-set-of-users), official |
| Deletion protection can skip removals above a threshold, 15% by default | Removal confirmed by query | HLD, LLD | [AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-connect-ds.html), official |
| Built-in sync schedules are daily or slower | The publisher starts each sync | ADR-007 | [AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-sync.html), official |
| Metadata is supplied per file | One page, one authority | HLD, ADR-003 | [AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-managed-ds-s3.html), official |
| Kiro clients differ in sign-in. Entra ID is documented for recent IDE and CLI versions | Q7 widened | HLD | [Kiro](https://kiro.dev/docs/mcp/configuration/), official |
| Kiro Crew can index local folders and query Bedrock knowledge bases directly | Alternative B; the single read path must be enforced in AWS | HLD | [Kiro](https://kiro.dev/docs/crew/features/knowledge), official |
| Outdated passages lowered answer quality even when current ones were also returned | Withdraw replaced pages instead of only labeling them | HLD | [Paper](https://arxiv.org/html/2503.04800v3), study on Wikipedia data |
| AI summaries of scientific texts often overgeneralize | Requirements keep their wording and exceptions | HLD | [Paper](https://arxiv.org/abs/2504.00025v1), study, abstract only |
| Agents loaded any available skill in only 62% of runs | Orientation text, and measuring whether agents ask | HLD | [Paper](https://arxiv.org/html/2604.04323v1), study on skills, not MCP |
| Google ties documents to owners, review dates and one canonical version | Ownership and review rules | HLD | [Book chapter](https://abseil.io/resources/swe-book/html/ch10.html), practitioner |
| Terragrunt reports dependencies as JSON inside a repository | No extraction component now | ADR-009 | [Terragrunt](https://docs.terragrunt.com/reference/cli/commands/find/), official |
| A RAG assistant that worked on 200 documents cited drafts and outdated policy at 14,000 pages | Supports labels and withdrawal | – | [Blog](https://hackernoon.com/i-built-a-rag-system-for-our-analytics-team-it-worked-great-until-we-added-real-data), practitioner, weak |

**Not found:** a measured report from a team running an internal knowledge service over MCP, or a study comparing short pages with whole documents for agents. The content check includes that comparison.

## 8. Left for the LLD

Page-reading mechanism, chunking, metadata format, deletion protection setting, removal time, private route enforcement, log content, sign-in flows for each client, agent credentials, sync permissions, orientation text delivery per client.
